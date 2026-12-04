# Claude entry point

Read [AGENTS.md](AGENTS.md) first; it is canonical. Then read [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) and [docs/LESSONS.md](docs/LESSONS.md). Context and lessons are not authority or proof of live state.

Local checks, browsers, and CI expectations are listed in [AGENTS.md — Stack and checks](AGENTS.md#stack-and-checks). Do not copy that list here; run what your task needs from that section.

`main` auto-deploys. Never merge or deploy without Parker's explicit **merge**. One task branch, one PR.

Repo-specific skills: [`.claude/skills/`](.claude/skills/) — use when a skill matches the task; they wrap existing docs and scripts and do not grant extra authority.

Do not add `.claude/settings.json` in this repo unless Parker asks.
