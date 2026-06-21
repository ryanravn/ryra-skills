# ryra-skills

Agent skills shipped onto [ryra](https://www.ryra.no/) machines.

## Skills

- [`develop-with-ryra`](./skills/develop-with-ryra/SKILL.md) — build a new
  service, app, API, or tool on a ryra machine as a managed ryra service.

## Layout

Each skill is a folder under `skills/<name>/` containing a `SKILL.md`. The
manifest in `.claude-plugin/plugin.json` lists the shipped skills.

```bash
scripts/list-skills.sh    # list every skill in the repo
scripts/link-skills.sh    # symlink skills into ~/.claude/skills for local use
```

Releases run through [changesets](https://github.com/changesets/changesets);
add a changeset for any skill change.

The repo scaffolding is derived from
[mattpocock/skills](https://github.com/mattpocock/skills) (MIT).
