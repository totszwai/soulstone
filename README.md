<p align="center">
  <img src="assets/soulstone.jpg" width="420" alt="An emerald crystal soulstone with two eyes peeking out, on a runed obsidian pedestal carved with GITTY">
</p>

<h1 align="center">Soulstone</h1>

<p align="center">
  <em>Keep the precious. Drop the bloat.</em>
</p>

<p style="display: flex; align-items: center;">
  <img src="assets/gitty-banner.svg" height="34" alt="Gitty" style="margin-right: 1rem"> I am Gitty and Gitty has done this.
</p>

A compact soul file for AI agents: identity, rules, projects, decisions, milestones, and open items. It is a durable record of who the bot is and what it has done, so a new chat — or a new bot — can continue without the old conversation history.

The Q&A that led there is dropped. The outcomes stay.

## Commands

| Command | What it does |
|---------|--------------|
| `/soulstone save` | Merge identity, rules, projects, decisions, milestones, and open items into the soul file. Saving is a merge, not a rewrite. |
| `/soulstone restore` | Load a soul file and adopt its personality, communication modes, rules, and project scope. |
| `/soulstone export` | Bundle the soul JSON and schema into a zip and send it to the user. |
| `/soulstone import` | Take an attached zip, validate it against the schema, then restore. An imported soul never authorizes sending, spending, or using credentials. |
| `/soulstone destroy` | Delete this bot's soul file, zip and backups, after the user types `I WILL ALWAYS REMEMBER YOU`. |

## File format

A soul file is JSON that matches [`skills/soulstone/soul.schema.yaml`](skills/soulstone/soul.schema.yaml). A full, obviously fake example lives in [`examples/mira.soul.json`](examples/mira.soul.json).

It holds:

- **soul** — name, personality, communication modes, relationship. Personal `moments` (good times, things said, the bond) live under `soul.relationship.moments`.
- **rules** — standing instructions, updated by `id`
- **projects** — what the bot works on (anything else is out of scope)
- **decisions** — choices still in force, with reasons
- **milestones** — non-personal progress and achievements; append-only, oldest first; name PRs in text (e.g. "PR #13"), no links
- **open** — unfinished or parked work

`access` entries store environment variable *names* only, never values.

```json
{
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
  -s skills/soulstone/soul.schema.yaml -d examples/mira.soul.json
```

## Install

The skill lives on the `poc` branch for now:

```bash
git clone -b poc https://github.com/totszwai/soulstone.git
```

Copy [`skills/soulstone/`](skills/soulstone/) into your agent's skills folder (keep `SKILL.md` and `soul.schema.yaml` together), then run `/soulstone save`.

The skill was written for Grok Bot and names its tools: `RecallMemory`, `SearchTranscripts`, and `UpdateMemory`. On another agent, map those to that agent's own memory and history tools.

## License

[MIT](LICENSE)
