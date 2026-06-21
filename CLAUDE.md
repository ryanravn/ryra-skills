Each skill lives in its own folder under `skills/<name>/` with a `SKILL.md`.

To add a skill, drop in `skills/<name>/SKILL.md` and add `"./skills/<name>"`
to `.claude-plugin/plugin.json`. `scripts/list-skills.sh` lists every skill;
`scripts/link-skills.sh` symlinks them into `~/.claude/skills` for local use.

Versioning and release run through changesets (`.changeset/`,
`.github/workflows/release.yml`): add a changeset for any skill change.
