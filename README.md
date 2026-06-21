# ryra-skills

Agent skills shipped onto [ryra](https://www.ryra.no/) machines. Installed onto
every supported agent (Claude Code, Codex) via [skills.sh](https://skills.sh) and
refreshed on a schedule by the box. The install is additive: it only manages the
skills listed here, so any skills you add yourself are left untouched.

## Skills

Model-invoked (the agent can reach for these on its own):

- [`develop-with-ryra`](./skills/develop-with-ryra/SKILL.md) — build a new
  service, app, API, or tool on a ryra machine as a managed ryra service.
- [`tdd`](./skills/tdd/SKILL.md) — test-driven, red-green-refactor development.
- [`grilling`](./skills/grilling/SKILL.md) — interview the user relentlessly to
  stress-test a plan before building.

User-invoked (reachable only when the human types the name):

- [`grill-me`](./skills/grill-me/SKILL.md) — kick off a `/grilling` session.

## Layout

Each skill is a folder under `skills/<name>/` containing a `SKILL.md` (plus any
companion files it references). The manifest in `.claude-plugin/plugin.json`
lists the shipped skills.

```bash
scripts/list-skills.sh    # list every skill in the repo
scripts/link-skills.sh    # symlink skills into ~/.claude/skills for local use
```

## Add your own skills

ryra only manages the skills in this repo. To add your own, point skills.sh at
your own repo (or a local folder) -- they install alongside ryra's and survive
the scheduled refresh:

```bash
npx skills@latest add <your-github-user>/<your-skills-repo>
```

## Releasing

Versioning and release run through
[changesets](https://github.com/changesets/changesets). Add a changeset for any
skill change:

```bash
npx changeset
```

The repo scaffolding is derived from
[mattpocock/skills](https://github.com/mattpocock/skills) (MIT).
