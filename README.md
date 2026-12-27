# gh-fetch

> [!WARNING]
> **Deprecated.** The GitHub CLI now ships [its own agent skill](https://github.com/cli/cli/tree/trunk/skills/gh), which covers more and is maintained alongside `gh`. Use that instead:
>
> ```bash
> gh skill install cli/cli gh
> ```
>
> You'll be prompted to choose your agent and where to install it.

An [agent skill](https://skills.sh) that tells AI coding agents to use the GitHub CLI (`gh`) when you share GitHub URLs — instead of web fetching.

## Why?

- `gh` is faster and returns structured data
- Already authenticated — no issues with private repos or rate limits
- No HTML parsing or content summarization needed
- Works with issues, PRs, repos, diffs, commits, gists, and more
