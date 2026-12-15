# Contributing

These guidelines apply to every repository in this organization unless a repository ships its own `CONTRIBUTING`.

## Issues

Use the issue templates. For a bug, include the version, reproduction steps, and expected versus actual behavior.
For a security problem, follow [SECURITY.md](SECURITY.md) instead.

## Pull requests

1. Fork, then branch from the default branch.
2. Keep each pull request to one concern.
3. Use a [Conventional Commit](https://www.conventionalcommits.org/) subject as the PR title, for example
   `feat(zip): add streaming extraction`. Releases derive the version from it.
4. Add tests for new behavior and confirm the status checks pass.

Library-specific rules (code style, build, API compatibility checks) live in the
[compress4j CONTRIBUTING guide](https://github.com/hominux/compress4j/blob/main/.github/CONTRIBUTING.adoc).

Contributions are accepted under the license the repository declares.

## Working with AI tools (optional)

You are the author of your change. AI tools make mistakes, so use them to help you, not to decide
the fix for you. Before you ask for review:

- read every changed line, and be able to explain why it is there
- run the repository's checks yourself; its `AGENTS.md` or `CONTRIBUTING` names them
- check claims in AI-written issue or pull request text against the code

If you use Claude Code, the steps below need two plugins:

```text
/plugin marketplace add austek/ustekai-skills
/plugin install pr-workflow-oss@ustekai-skills
/plugin install pr-review-toolkit@claude-plugins-official
```

The steps need `pr-workflow-oss` 1.23.0 or later. If Claude Code does not find a short command
name below, add the plugin prefix, as in `/pr-workflow-oss:next-issue`.

1. `/next-issue`, if you don't know what to work on. Tell it to ask you before it opens or updates
   a pull request.
2. Or work on an issue yourself. Understand the problem before you accept a fix.
3. `/review-pr-oss --uncommitted` for changes you have not committed, or `--branch` for committed
   ones. Judge each finding yourself.
4. `/create-pr-oss`. Ask it to show you the description before it posts.
5. `/review-pr-oss <pr> --pending`, and read the draft before you submit it.
6. `/land-pr-oss <pr> --autonomy off` or `/babysit-pr-oss <pr> --autonomy off`, so that every push
   waits for you.
