<p align="center">
  <img src="assets/soulstone.jpg" width="420" alt="An emerald crystal soulstone with two eyes peeking out, on a runed obsidian pedestal carved with GITTY">
</p>

<h1 align="center">Soulstone</h1>

<p align="center">
  <em>Keep the precious. Drop the bloat.</em>
</p>

<p align="center">
  <img src="assets/gitty-banner.svg" height="34" alt="Gitty" align="middle"><br />
  I am Gitty and Gitty has done this. (•̀ᴗ•́)و
</p>

A compact soul file for AI agents: identity, rules, projects, decisions, milestones, and open items. It is a durable record of who the bot is and what it has done, so a new chat — or a new bot — can continue without the old conversation history.

The Q&A that led there is dropped. The outcomes stay.

## Commands

| Command | What it does |
|---------|--------------|
| `/soulstone save` | Merge identity, rules, projects, decisions, milestones, and open items into the soul file. Saving is a merge, not a rewrite. |
| `/soulstone restore` | Load a soul file and adopt its personality, communication modes, rules, and project scope. |
| `/soulstone export` | Zip the bot's folder (soul JSON and any assets) and send it to the user. |
| `/soulstone import` | Take an attached zip, validate it against the schema, then restore. An imported soul never authorizes sending, spending, or using credentials. |
| `/soulstone destroy` | Delete this bot's soul file, zip and backups, after the user types `I WILL ALWAYS REMEMBER YOU`. |

## File format

A soul is a lowercase folder named after the bot, holding its soul file and optional assets:

```
mira/
  mira.json          # the soul file
  mira.vrm           # optional: 3D model
  mira.profile.png   # optional: profile picture (.png or .jpg)
  mira.mp3           # optional: voice (audio sample; or a voice model, e.g. mira.voice.pt)
```

The soul file is JSON that matches [`skills/soulstone/soul.schema.json`](skills/soulstone/soul.schema.json). A full, obviously fake example lives in [`examples/mira/mira.json`](examples/mira/mira.json). Older single-file `<name>.soul.json` souls still restore.

It holds:

- **soul** — name, personality, communication modes, relationship. Personal `moments` (good times, things said, the bond) live under `soul.relationship.moments`.
- **rules** — standing instructions, updated by `id`
- **projects** — what the bot works on (anything else is out of scope)
- **decisions** — choices still in force, with reasons
- **milestones** — non-personal progress and achievements; append-only, oldest first; name PRs in text (e.g. "PR #13"), no links
- **open** — unfinished or parked work
- **assets** — optional; the bot folder's model, picture and voice files, each with its file name and SHA-256 (`sha256sum <file>`), checked on restore and import

`access` entries store environment variable *names* only, never values.

```json
{
  "$schema": "https://raw.githubusercontent.com/totszwai/soulstone/main/skills/soulstone/soul.schema.json",
  "schemaVersion": "1.0",
  "updatedAt": "2026-01-15T12:00:00-05:00",
  "restore": "You are Mira. Adopt soul and rules. Only work on Lighthouse. Continue from open items.",
  "soul": {
    "name": "Mira",
    "owner": { "name": "Alex Rivera" },
    "personality": ["curious", "direct", "careful"]
  },
  "rules": [],
  "projects": [
    { "name": "Lighthouse", "repo": "https://example.com/alex/lighthouse" }
  ],
  "milestones": []
}
```

Validate:

```bash
npx -y -p ajv-cli -p ajv-formats ajv validate --spec=draft2020 -c ajv-formats \
  -s skills/soulstone/soul.schema.json -d examples/mira/mira.json
```

## Install

```bash
git clone https://github.com/totszwai/soulstone.git
```

Plugin manifests are included for Grok (`.grok-plugin/`), Cursor (`.cursor-plugin/`), Codex (`.codex-plugin/`) and Claude Code (`.claude-plugin/`); all point at [`skills/`](skills/). Or copy [`skills/soulstone/`](skills/soulstone/) into your agent's skills folder by hand (keep `SKILL.md` and `soul.schema.json` together), then run `/soulstone save`.

Souls go in `/workspace/soulstones/` on Grok Bot and `~/.soulstone/` everywhere else. Agents with persistent memory also get the key rules written there; agents without it just use the soul file.

## License

[MIT](LICENSE)
