# Contributing

Better Writing is no longer maintained, and it does not take new pull requests. Contribute to [Blue Pencil](https://github.com/danjdewhurst/blue-pencil), the new version of this skill, instead. The rest of this file is kept as a record of how the repo worked.

## Keep the skill lean

Put core workflow guidance in [SKILL.md](./skills/better-writing/SKILL.md), and move detailed pattern lists or examples into [references/](./skills/better-writing/references/). Both live in `skills/better-writing/`. Keep every file the skill needs in that folder as a real file, because skills.sh and manual installs copy that folder only. Do not add a `SKILL.md` at the repo root: skills.sh would then install the whole repo, and Claude Code would load the skill twice. If you change `LICENSE`, copy it to `skills/better-writing/LICENSE` as well; `scripts/validate.py` checks that the two match. Agents load `SKILL.md` on every trigger and read `preflight.md` before delivery. Every rewrite, draft, or review that is not a light edit also reads `ai-writing-patterns.md` and `structures-and-phrases.md`. Every line in those four files costs something on almost every use. The other references are read only when a step needs them.

Avoid bulky documentation the agent does not need. Keep examples factual, concise, and easy to audit.

## Adding a newly observed tell

Pull requests adding tells were welcome while the repo was maintained. They had to bring at least one real example of the tell in model output and a false-positive note: where the same word or structure is fine in human writing. Date the addition in [CHANGELOG.md](./CHANGELOG.md). Changes and retirements get dated too; a pattern that fades from current model output is marked as legacy rather than deleted.

## Checking a change

Run the repo checks. CI runs the same four on every pull request:

```bash
python3 scripts/validate.py                  # frontmatter, fixtures, splits, symlinks, agent configs
python3 scripts/lint_prose.py                # the repo docs pass the skill's own audit
python3 evals/run_evals.py --all evals/examples  # checker self-test against the hand-written examples
python3 -m unittest discover -s tests            # unit tests for the scripts and the eval statistics
```

CI also checks the plugin and marketplace manifests with `claude plugin validate`. The Claude Code version it uses is pinned in [.github/tools/package.json](./.github/tools/package.json), and Dependabot opens a pull request to bump it once a month, at least a week after each release. Do not install that package; it exists only to hold the pin.

If you touched `SKILL.md` or anything in `references/`, run the evals with a real model before and after the change:

```bash
python3 evals/run_skill.py --split dev --arm both --repeats 5
```

Say in the pull request what changed between the two reports, and read the rewrites in `evals/outputs/` as well as the pass counts. Tune on the dev split only; the held-out fixtures are for confirmation. The runner needs the Claude Code CLI on PATH with working credentials. [evals/README.md](./evals/README.md) explains the arms, the repeats, the intervals, and how to add a fixture.

## Opening the pull request

- Use a [conventional commit](https://www.conventionalcommits.org/) title, since release-please sets the version from it: `feat:` for new patterns, checks, or fixtures, `fix:` for corrections, and `feat!:` or a `BREAKING CHANGE:` footer for anything listed under [Releases](./README.md#releases).
- Add a dated entry to [CHANGELOG.md](./CHANGELOG.md) for a change to the skill, the fixtures, the eval tooling or CI. A typo, a dependency bump or a release pull request needs none. release-please runs with `skip-changelog: true`, so that file is the only written record of why the skill changed. The pull request template has a reminder.
- Do not edit version numbers by hand. release-please bumps them.
- Write new prose in British English with sentence-case headings. The repo's own docs follow the catalogue.

## Files for the maintainer's agent runs

`CLAUDE.md` and `scripts/issue-worktree.sh` are for the maintainer's automated agent runs, which share one checkout of the repo. Each run gets its own git worktree, so concurrent runs do not overwrite each other. Neither file applies to a clone that only one person or agent uses at a time. If several agents work in your clone at once, give each one its own `git worktree`. The script exits unless `PAPERCLIP_WORKSPACE_CWD` and `PAPERCLIP_AGENT_ID` are set.

## Reporting problems

Use the [issue templates](https://github.com/forjd/better-writing/issues/new/choose). If the skill over-edited clean prose, include the input, the brief, and the output. Questions about AI-detector scores are answered in [why detector scores are not a check](./evals/README.md#why-detector-scores-are-not-a-check). For security issues, follow [SECURITY.md](./SECURITY.md) instead of opening a public issue.
