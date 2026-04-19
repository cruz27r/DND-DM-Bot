# DND Scribe Bot — Design Spec
**Date:** 2026-03-26
**Project:** DND-DM-Bot
**Repo:** `/Users/itocruz/Desktop/Projects/DND-DM-Bot/`

---

## Context

The DM wants a Discord bot that sits in voice chat during D&D sessions, records all audio, and produces rich post-session summaries with speaker attribution. The bot also maintains a persistent campaign library so it can reference character moments, story arcs, and past sessions when generating summaries. The recordings are preserved with word-level timestamps to enable future audio clip extraction of notable quotes.

---

## Stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Runtime | Node.js + TypeScript | Type safety, strong Discord.js ecosystem |
| Discord | discord.js v14 + @discordjs/voice | Current standard, voice capture support |
| Audio encoding | ffmpeg (system) + prism-media | Required by @discordjs/voice for PCM→Opus |
| Transcription | Deepgram SDK (`@deepgram/sdk`) | Speaker diarization, word-level timestamps, 200 free hrs/yr, Node.js SDK |
| Summaries | Anthropic SDK (`@anthropic-ai/sdk`) + claude-haiku-4-5 | Cost-effective for long transcripts |
| Campaign library | `better-sqlite3` | Simple, file-based, no server needed, easy to inspect |
| Env management | `dotenv` | Standard |

---

## Architecture

### Data Flow

```
Voice Channel
  → @discordjs/voice (mixed PCM audio stream)
  → Chunker (rolling 10-min WAV files → recordings/session-YYYY-MM-DD-HH-MM/)
  → Deepgram API (pre-recorded transcription, speaker diarization enabled)
  → Chunk transcripts (JSON with word-level timestamps + speaker labels)
  → Stitcher (merge all chunks → single ordered transcript)
  → Claude haiku (summary prompt + campaign context from SQLite)
  → Discord embed (posted to configured text channel)
  → SQLite save (session, transcript, summary, key_moments)
```

### Project Structure

```
DND-DM-Bot/
├── src/
│   ├── commands/
│   │   ├── record.ts         — /record start | stop
│   │   ├── session.ts        — /session summary | list
│   │   └── campaign.ts       — /campaign set-channel | add-character | info
│   ├── voice/
│   │   ├── recorder.ts       — joins VC, manages chunked audio capture
│   │   └── stitcher.ts       — merges chunk transcripts, normalizes timestamps
│   ├── services/
│   │   ├── transcription.ts  — Deepgram integration (pre-recorded mode)
│   │   └── summarizer.ts     — Claude integration, D&D-aware prompt
│   ├── data/
│   │   └── library.ts        — SQLite wrapper (sessions, characters, key_moments)
│   ├── events/
│   │   └── voiceState.ts     — auto-join logic on voiceStateUpdate
│   ├── deploy-commands.ts    — registers slash commands with Discord API
│   └── index.ts              — bot entry point, client init, event binding
├── data/
│   └── campaign.db           — SQLite database (gitignored)
├── recordings/               — temp audio chunks (gitignored)
├── docs/
│   └── superpowers/specs/
│       └── 2026-03-26-dnd-scribe-bot-design.md
├── .env                      — secrets (gitignored)
├── .env.example              — committed template
├── .gitignore
├── package.json
└── tsconfig.json
```

---

## Slash Commands

| Command | Options | What it does |
|---------|---------|-------------|
| `/record start` | `session-name` (optional) | Bot joins caller's voice channel, starts chunked recording |
| `/record stop` | — | Stops recording, processes all chunks, posts summary embed |
| `/session summary` | `session` (autocomplete) | Posts summary of a past session |
| `/session list` | — | Lists all recorded sessions with dates |
| `/campaign set-channel` | `channel` | Sets text channel where summaries are auto-posted |
| `/campaign add-character` | `name`, `player`, `description` | Registers a player character in the library |
| `/campaign info` | — | Shows registered characters and session count |

---

## Auto-Join Behavior

- Triggered by `voiceStateUpdate` event
- Bot joins when a configured voice channel reaches `AUTO_JOIN_MIN_MEMBERS` (default: 2)
- Bot leaves automatically when the channel drops below threshold
- Auto-join can be enabled/disabled per guild via `/campaign set-channel`
- Manual `/record start` always works regardless of auto-join setting

---

## Database Schema (SQLite)

```sql
CREATE TABLE sessions (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  name        TEXT NOT NULL,
  date        TEXT NOT NULL,                  -- ISO 8601
  channel_id  TEXT NOT NULL,
  status      TEXT DEFAULT 'recording',       -- recording | processing | complete | failed
  transcript  TEXT,                           -- JSON: [{speaker, text, start_ms, end_ms}]
  summary     TEXT,                           -- markdown from Claude
  created_at  TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE characters (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  name        TEXT NOT NULL,                  -- character name
  player      TEXT NOT NULL,                  -- Discord display name
  description TEXT,                           -- backstory/notes for Claude context
  created_at  TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE key_moments (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  session_id  INTEGER REFERENCES sessions(id),
  start_ms    INTEGER NOT NULL,               -- timestamp in recording (for future clip feature)
  end_ms      INTEGER NOT NULL,
  speaker     TEXT,                           -- Deepgram speaker label
  quote       TEXT NOT NULL,
  context     TEXT                            -- surrounding narrative context
);
```

---

## Transcription (Deepgram)

- **Mode:** Pre-recorded (not streaming) — audio file uploaded after each chunk
- **Features enabled:** `diarize: true`, `punctuate: true`, `utterances: true`, `smart_format: true`
- **Custom keywords:** Populated from `characters` table before each transcription call — improves accuracy for character/place names
- **Chunk size:** 10 minutes (configurable via `CHUNK_DURATION_MINUTES` env var)
- **Output per chunk:** Array of `{ speaker: string, text: string, start_ms: number, end_ms: number }`
- **Stitcher:** Offsets timestamps from each chunk by its position in the session, merges into single ordered array

---

## Summary Generation (Claude)

**Model:** `claude-haiku-4-5-20251001` (fast, cheap, handles long transcripts well)

**Prompt structure:**
```
System: You are a D&D session chronicler. You write vivid, engaging session recaps
        for a group of players. Use the character roster and past session context
        to write accurate, personalized summaries.

User: [Character roster from DB]
      [Last 3 session summaries for continuity]
      [Full transcript with speaker labels]

      Write a session summary with these sections:
      1. Narrative Recap (3-5 paragraphs of prose)
      2. Key Events (bullet list)
      3. Character Spotlights (one moment per registered character)
      4. Open Threads & Cliffhangers
      5. Notable Quotes (5 most memorable lines, with speaker)
```

**Output:** Markdown, posted as a Discord embed with sections as fields.

---

## Discord Embed Output

Posted to configured channel on `/record stop`:

```
[Session Name] — [Date]
━━━━━━━━━━━━━━━━━━━━━━━

📖 NARRATIVE RECAP
[prose]

⚔️ KEY EVENTS
• ...
• ...

✨ CHARACTER SPOTLIGHTS
[Player]: [moment]

🪢 OPEN THREADS
• ...

💬 NOTABLE QUOTES
"[quote]" — [Speaker]
```

---

## Environment Variables

```env
# Discord
DISCORD_TOKEN=
DISCORD_CLIENT_ID=
DISCORD_GUILD_ID=         # for dev (guild-scoped commands deploy instantly)

# Deepgram
DEEPGRAM_API_KEY=

# Anthropic
ANTHROPIC_API_KEY=

# Bot behavior
AUTO_JOIN_CHANNEL_ID=     # voice channel ID to auto-join (optional)
AUTO_JOIN_MIN_MEMBERS=2
CHUNK_DURATION_MINUTES=10
SUMMARY_CHANNEL_ID=       # text channel where summaries are posted
```

---

## Error Handling

| Failure point | Behavior |
|--------------|----------|
| Bot kicked from VC mid-session | Saves chunks collected so far, marks session as partial, still attempts transcription |
| Deepgram API error on a chunk | Retries once with exponential backoff; if still fails, logs chunk as missing and continues |
| Claude API error | Posts raw transcript to channel as fallback; session still saved |
| No audio captured | Reports "no audio detected" in Discord, cleans up temp files |
| Bot crashes during recording | Chunks already written to disk survive; manual `/record stop` can resume processing |

---

## Future Features (not in scope now)

- **Audio clips:** `key_moments` already stores `start_ms`/`end_ms` — clip extraction via ffmpeg can be added later
- **Campaign export:** Export full campaign as PDF/Markdown
- **Supabase migration:** SQLite schema maps directly; migration is a copy operation
- **Real-time captions:** Deepgram streaming mode can replace pre-recorded mode if desired

---

## Verification Plan

1. **Unit:** `recorder.ts` chunk rotation logic — verify files written at correct intervals
2. **Integration:** Send a sample WAV to Deepgram SDK, verify diarized transcript returned
3. **Integration:** Send sample transcript + characters to Claude, verify all 5 summary sections present
4. **E2E:** Join a real Discord VC, speak for 2+ minutes, run `/record stop`, verify embed posted
5. **Resilience:** Kill bot mid-session, restart, verify chunks on disk survive and can be processed
