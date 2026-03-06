# gh-fetch

An [agent skill](https://skills.sh) that tells AI coding agents to use the GitHub CLI (`gh`) when you share GitHub URLs — instead of web fetching.

## Why?

- `gh` is faster and returns structured data
- Already authenticated — no issues with private repos or rate limits
- No HTML parsing or content summarization needed
- Works with issues, PRs, repos, diffs, commits, gists, and more

## Install

```bash
npx skills add retlehs/gh-fetch
```

Supports Claude Code, Cursor, Codex, and [30+ other agents](https://github.com/vercel-labs/skills#supported-agents).
