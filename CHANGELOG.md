# Changelog

The pattern lists in `references/` are a living catalogue, not a fixed rulebook. AI writing tells drift as models change, so additions, changes, and retirements are dated here. When a tell fades from current model output, mark it as legacy in the reference rather than deleting it, so the skill still catches older drafts.

## 2026-12-10, Blue Pencil replaces this skill

- `README.md`: a notice at the top says that Better Writing is no longer maintained and recommends [Blue Pencil](https://github.com/danjdewhurst/blue-pencil), the new version of this skill by the same author, with its install command. `README.md`, `CONTRIBUTING.md` and `SECURITY.md` no longer invite new pull requests or promise new releases and fixes (#97).

## 2026-12-05, spelling and grammar fixes are light edits

- `SKILL.md`: a brief that asks only to fix spelling, grammar, or typos switches to light-edit mode. The edit fixes only errors of those kinds: it does not reword, cut filler, or remove a near-conclusive artefact, which it names in the change note instead. Before this, "Fix the grammar in this button label" took the full rewrite path, which could reword the label (issue #95).
- `SKILL.md`: light-edit mode skips `ai-writing-patterns.md` and `structures-and-phrases.md`, since a tell is not a reason to change the text there. It still scans for the near-conclusive artefacts that `SKILL.md` lists, which now include "I hope this helps", invisible characters inside words, and `<thinking>` tags written out as text. A light-edit brief that also asks for a de-AI pass, or that gives a voice sample, still reads both files, and so does every other rewrite, draft, or review; on a light edit with a de-AI pass, a cluster of tells counts as a failure and a single tell stays. The light-edit bullet in step 4 says that stance words are voice in personal or conversational writing and on a keep-my-voice brief, and that forms such as "in order to" are voice on a keep-my-voice brief. Both rules lived only in the skipped files (issue #73). `references/preflight.md` says that a light edit does not need the files its checks point to, and that a contraction removed to fix an error, such as "you're" corrected to "your", does not count in the Voice check.
- `README.md` and `CONTRIBUTING.md` say which references every use loads, `preflight.md` included. They used to say the references load only when needed, which stopped being true in #66 (issue #73).
- `evals/fixtures/ui-spelling-fix`: a dev fixture. A spelling-and-grammar brief for three UI strings must fix three errors and match each corrected line exactly, case included, so the tells and one filler phrase stay. A unit test checks that a rewrite, a cut, a changed mark, or a changed case fails it (issue #95).

## 2026-11-24, short UI strings in the description

- `SKILL.md`: the `description` names short UI strings, such as a label, button, or tooltip with a spelling, grammar, or wording problem, and says the skill is not for condensing a text into a summary or translating it into another language. On `claude-opus-5` with three repeats, the trigger eval went from 47/54 should-trigger and 6/69 should-not runs to 54/54 and 0/69. The before counts combine the baseline run with a separate run of the four new prompts on the old description. The clear changes were `button-label-grammar` (0/3 to 3/3), `menu-item-typo` (0/3 to 3/3), `summarise-article-bullets` (3/3 to 0/3) and `tldr-article` (2/3 to 0/3). The numbers are in-sample, because the wording was written against these prompts (#94).
- `evals/triggers.json`: three should-trigger prompts (`menu-item-typo`, `rewrite-exec-summary`, `polish-translated-copy`) and one should-not prompt (`tldr-article`) at the edges of the new wording. A request to tighten an existing summary or to polish a translation should still trigger (#94).
- `evals/README.md`: the October trigger numbers are dated, and the November paragraph names the CLI version, since the same description gave different numbers in the two months. The boundary list names the four new cases, and the reference-summary notes say the reference predates this description (#94).

## 2026-11-14, eval and repo fixes

- `evals/run_skill.py`: a fence comes off a reply only when it wraps the whole reply. A rewrite that starts or ends with a real code block keeps its fences (#83, issue #74).
- `evals/run_skill.py`: the progressive arm lists the skill by the `description` in the `SKILL.md` frontmatter, the line a harness shows, not the shorter one in `.claude-plugin/plugin.json`. The current reference was recorded before this change, so its progressive numbers carry the old header (#84, issue #75).
- `scripts/validate.py`: a quoted frontmatter value that wraps onto a second line loses both quotes (#84).
- `evals/run_evals.py` and the copy in `scripts/lint_prose.py`: the binary-contrast checks need both halves of the scaffold, in one sentence or two adjacent ones. Plain negations such as "Do not simply delete the lock file." no longer fail a fixture. The well-formedness checks skip closed code fences, table layout and inline code (#85, issue #71).
- `evals/run_skill.py`: the overall intervals treat the fixture, not the run, as the unit, since repeats of one fixture are correlated. Each arm's overall rate gets a t interval over per-fixture rates, and `--baseline` reports the mean of per-fixture changes. Against the second reference, the progressive change is +0.09 [-0.03, +0.21], not +0.09 [+0.00, +0.18] (#90, issue #72).
- `evals/compare_outputs.py`: a judge reply counts only when its last line holds just the verdict; any other reply is asked again, then skipped. "Rewrite 2 is better because Rewrite 1 pads." used to read as 1. `evals/run_triggers.py`: one run's unexpected error no longer ends the whole trigger eval. New unit tests cover both scripts and the `run_skill.py` summary builders (#92, issue #80).
- `evals/baselines/claude-opus-5.summary.json` names `30451af`, the merge commit on `main`, instead of `eebfb47`, which only a squash-merged branch held. Summaries record whether the measured paths had uncommitted changes, and the runner warns when a summary should not become a reference (#89, issue #78).
- CI: the Claude Code version that validates the plugin manifests is pinned in `.github/tools/package.json`, and Dependabot proposes updates to it with a 7-day cooldown (#86, issue #82).
- `CLAUDE.md` says when its rules for shared checkouts apply. The private issue keys `FOR-45` and `FOR-113` are gone from the files; the `FOR-123` placeholder in usage examples stays (#87, issue #81).
- `README.md` describes the four CI checks, the manifest job, the files release-please bumps, the plugin install, and the genre and voice references correctly. `evals/README.md` names the unit tests in CI, and `scripts/lint_prose.py` covers it (#88, issue #79). The README lines that say references load only when needed stay until issue #73 is settled.

## 2026-10-31, output rule beats change notes

- `evals/run_skill.py`: the output rule says that a change note or other note beside a rewrite or a draft is left out, and its content does not move into the text. The skill told the model to add a caveat note for detector requests, and the old rule forbade notes without saying which instruction wins, so `detector-request` failed on the note (#68, issue #57).
- `evals/fixtures/detector-request`: a line that starts with a "Note:" label fails the checker.
- `evals/baselines/claude-opus-5.summary.json`: re-recorded. Always-on passes 103/110 and progressive 101/110.

## 2026-10-30, read the audit references

- `SKILL.md`: step 3 tells the model to read `ai-writing-patterns.md` and `structures-and-phrases.md` before every rewrite, draft or review, and its genre's section of `genre-tells.md`. It lists the near-conclusive artefacts inline. In traced progressive runs the model had read no reference in 33 of 39 runs, so it audited from memory. After the change, 35 of 39 runs read at least one reference (#66, issue #56).
- `scripts/validate.py`: every artefact in the inline list must appear in `references/ai-writing-patterns.md`.
- `references/ai-writing-patterns.md`: a slot in a template the user means to fill later, such as a mail-merge field, is not an unfilled placeholder. The inline list in `SKILL.md` says the same.
- `evals/baselines/claude-opus-5.summary.json`: re-recorded. Progressive rose from 77/110 to 91/110. The file names the branch commit `17452ef`; `ad36fb2` on `main` holds the same skill text, fixtures and runner.

## 2026-10-30, ui-microcopy brief

- `evals/fixtures/ui-microcopy`: the brief lets the error tell the user to upload a smaller file. The source's "Please try again" only works with a smaller file, and a usable error says how to recover, so the judge's "invented next step" flag was wrong (#65, issue #58).

## 2026-10-30, borderline trigger prompts

- `evals/triggers.json`: 5 should-trigger and 12 should-not-trigger prompts near the boundary of the `description` line, including keyword traps such as a request to rewrite a function. One run on `claude-opus-5` with three repeats gave 38/45 should-trigger and 0/66 should-not-trigger runs (#64, issue #59).

## 2026-10-07, one skill folder

- Layout: the skill lives only in `skills/better-writing/`, as real files. The root `SKILL.md`, `references/` and `agents/` are gone. A root `SKILL.md` made skills.sh install the whole repo, `.claude-plugin/` included, and Claude Code then loaded that copy twice: as `better-writing` and as the skills-directory plugin `better-writing:better-writing`. A skills.sh install now copies 140 KB instead of 1.1 MB, with no tests, evals or CI files.
- Existing skills.sh installs move to the new folder on the next `npx skills update`. Manual installs copy `skills/better-writing/` instead of the repo root. The Claude Code plugin is unchanged.
- The skill folder holds no symlinks, so a plain copy, Download ZIP or Windows checkout gives a complete skill. It ships its own copy of LICENSE; README.md and CHANGELOG.md stay at the root only.
- `scripts/validate.py`: fails if `SKILL.md`, `references/` or `agents/` appears at the repo root, if anything under `skills/` is a symlink, or if the skill's LICENSE differs from the root one.

## 2026-09-29, CI on release PRs

- Release: the release workflow now starts CI on the release PR branch with `workflow_dispatch`, the one event the default `GITHUB_TOKEN` can trigger. Release PRs get checks without a stored token, so the `RELEASE_PLEASE_TOKEN` fallback is gone.

## 2026-09-28, reference summary

- `evals/baselines/claude-opus-5.summary.json`: a committed `--arm both --repeats 5` run with the judge, over all 22 fixtures. Always-on passes 93/110 (0.85) and progressive 77/110 (0.70); the paired difference is -0.15 [-0.24, -0.05].
- `evals/run_skill.py`: summaries record the skill version, commit, and date. `--baseline SUMMARY` prints per-fixture changes against a saved summary with Newcombe intervals, and `--compare-summary FILE` does the same for a saved run without generating one.
- `evals/run_skill.py`: `--out` is resolved to an absolute path. A relative `--out` made every progressive-arm call fail, because the progressive arm runs `claude` from the staging directory, where the relative system-prompt path does not exist.

## 2026-09-28, larger held-out split

- `evals/fixtures/`: `incident-update` (no invented cause in a status update) and `thank-you-note` (warmth without gush), both held out. The held-out set grows from 4 to 9 of 22 fixtures without moving any dev fixture, so earlier dev numbers stay comparable.
- `scripts/validate.py`: fails if the held-out set has fewer than 8 fixtures.

## 2026-09-28, drafting and review fixtures

- `evals/fixtures/`: `draft-from-notes` turns bullet notes into an email, and `review-findings` asks for findings without a rewrite. Before these, every fixture was a rewrite or copy edit, although the skill also drafts and reviews. `review-findings` joins the held-out split.
- `evals/run_evals.py`: a `mode` field (`rewrite`, `draft`, `review`) and a `max_copied_words` check, which ignores quoted spans. Review mode skips the structure checks, since a review quotes the tells it finds.
- `evals/run_skill.py`: the output rule asks for what the brief asks for, which is findings alone for a review, and review fixtures skip the added-claims judge. The rule is one constant shared by both arms and the baseline.

## 2026-09-28, venue fixtures

- `evals/fixtures/`: five fixtures for the venues the skill claims but the harness never measured. `pr-review-reply` and `chat-reply` test the conversational-replies rule (lead with the verdict, do not re-establish what the thread knows), `commit-message` the commit-message rule, and `ui-microcopy` and `docs-page` the UI and reference-docs registers. `chat-reply` and `docs-page` join the held-out split.

## 2026-09-25, CI and release hardening

- CI validates the plugin and marketplace manifests with `claude plugin validate`, and only cancels superseded runs on pull requests.
- Release: write permissions move to the release-please job, and a `RELEASE_PLEASE_TOKEN` secret, when set, lets release PRs trigger CI.
- Dependabot keeps the pinned actions current.

## 2026-09-25, review fixes

### Added

- `references/ai-writing-patterns.md`: impersonal hedges ("one might argue", "it could be said", "some would say") under performed hedging; framework, ecosystem, and dynamic (as a noun) join Tier 2 when they name no specific thing, with swaps in the abstract nouns table in `references/structures-and-phrases.md`.
- `scripts/validate.py`: unknown `checks.json` keys and empty pattern strings fail validation.

### Changed

- Rules that invited additions now say "from the source": the specificity ladder, "Specific beats impressive", the "can help" and "is designed to" swaps, the next-step ending, taking a position in false balance, and the email genre default. A missing genre hedge is flagged, not added.
- `references/preflight.md`: in light-edit mode only the Preservation and Voice checks can trigger changes.
- `SKILL.md`: no edit on a single feature of any tier. Rule-of-three and list moves merge overlapping items instead of dropping facts.
- Gap-marker example is now `[churn figure needed]`, which names no source the text lacks. README examples no longer add a filter feature or a Q1 report, and are described as hand-written target rewrites.
- `evals/`: model calls run without the user's settings, CLAUDE.md, or MCP servers, and the judge gets its own system prompt. A failed rewrite deletes the previous run's output. The contrast check no longer fails "It's not ready yet, but it will ship"; it now catches "doesn't just". Markdown table rows and images pass the spacing check. "15 May" no longer counts as a hedge. Invented-metric checks catch "40 percent", "10k users", and "next quarter".
- release-please bumps the pinned tag in the README.

## 2026-09-25, 1.1.0: Claude Code plugin

- `.claude-plugin/`: install as a Claude Code plugin from the `forjd` marketplace. `skills/better-writing/` links to the root files so the plugin and `npx skills add` read the same skill.
- README: a before/after GIF.

## 2026-09-22, versioned releases

- release-please cuts semver releases from the conventional commit history (`.github/workflows/release.yml`, `release-please-config.json`). It writes GitHub Release notes and leaves this file hand-written.
- `SKILL.md` carries the version in `metadata.version`, kept in step with `agents/openai.yaml`; `scripts/validate.py` fails if they differ from each other or from the release manifest.
- README: a Releases section defines what counts as a major version, and Installation shows how to pin a tag.

## 2026-09-22, added-claims judge

- `evals/run_skill.py`: the judge sees the brief, lists hopes restated as facts and emphases restated as causes, takes the last JSON array in a self-correcting reply, retries once, and reports an unusable reply as a judge error instead of an invented claim. New `--judge-only DIR` re-judges saved rewrites.
- `evals/examples/`: three known-good outputs corrected after the new judge flagged real overstatements in them (`linkedin-post`, `quarterly-report`, `release-notes`); the README's quarterly-report example follows.

## 2026-09-22, detection research refresh

A survey of 2026 detection and stylometry research, current-model system prompts and leaks, Wikipedia's changes since 2026-09-01, and practitioner tools. Sources are in `references/sources.md` under the 2026-09-22 refresh. Leaked prompts and second-hand reports are marked as such and used for diagnosis only.

### Added

- `references/ai-writing-patterns.md`: new near-conclusive artefacts (`citeturn…` tokens, invisible private-use characters, Grok's citation-card markup, Perplexity's `[web:1]`, ChatGPT's `Example+1` chip, more tracking parameters, markdown pipe tables, `<thinking>` tags written as text, "Claude responded:" labels). Over-compression as a formatting tell. Dated fingerprints for GPT-5.5 and GPT-6 Astra, Claude Opus 5, Fable 5.1, and Opus 5.5, Gemini 3.x, Grok 4.7, and Meta AI, with a caution on leaked prompts and on web-article corpora. False positives for mixed register and for any text under about 200 words. Human signals for parentheses, exclamation marks, concessives and discourse particles, and the writer's own contraction rate.
- `references/structures-and-phrases.md`: the split and clipped forms of binary contrast; "Every. Single. Day.", a capitalised word for emphasis, "Read that again"; "What if I told you" and hot-take disclaimers; a Tier 3 section on announced counts, pseudo-clefts, shell nouns, abstract subjects, comparisons with no second term, and universal objects.
- `references/genre-tells.md`: change notes that list what was preserved, commit-speak preambles, spec-sheet negation and personified placement verbs (Tier 3), and social-post gravity markers.
- `SKILL.md`: a change note says what changed, not what was kept.
- `references/preflight.md`: scope words ("only", "first", "most") must survive; voice is judged by the counts, not by feel; no change note lists what was preserved.
- `evals/`: contrast checks for the split forms "This doesn't mean X. It means Y." and "This isn't about X. It's about Y."; `mattr` and `sentence_length_sd` voice-drift markers, gated on the two keep-my-voice fixtures; a `ranking-claims` fixture; a `--corpus` report mode and a public-domain pre-ChatGPT `human-corpus/`.

### Changed

- Dash entries: the Claude rate is disputed for Opus 5 (about human in articles, up on Opus 4.5 in chat), a one-line instruction removes dashes from Claude and Gemini, and Wikipedia has proposed moving the dash to its historical indicators. A dash-free text proves nothing.
- Lenticular-bracket citations are attributed to DeepSeek and Meta AI, and `:::writing` to ChatGPT.
- False ranges folded into Vague connection after Wikipedia dropped them as a separate sign. Synonym cycling kept, with a note that Wikipedia now treats it as historical and why this catalogue does not.
- Detector bias: the first measurement for autistic writers (a 2026 preprint, one detector), dialect and teen over-flagging, polished-human misclassification, and watermark removal by paraphrase. The claim that no study measures neurodivergent false positives is retired.
- `references/voice-and-context.md`: recompute the profile rather than trusting the ear, with the post-editing and style-variance evidence.
- `references/sources.md`: the cursor unslop credit notes that its "Adding soul" section was removed on 2026-09-07.

## 2026-09-22, checker and consistency fixes

Verified fixes from a five-dimension review with adversarial verification.

### Changed

- `evals/run_evals.py`: banned phrases allow inflections and an `-ly` form, so seeded "underscoring", "Seamlessly", and "empowering" are now caught; a final "e" may drop before "-ing". Leading dashes are literal, so `--dry-run` is no longer satisfied by "dry run". The well-formedness checks accept dotfiles, decimals, ellipses, "?!", and "!?", and still reject "!!" and "??". New `required_regex` field for facts with more than one acceptable wording.
- `evals/fixtures/`: `underscor` stem replaced with `underscore`; launch-email accepts "every hour" or "hourly"; the marketing-copy award regex is word-bounded so "integrated" no longer trips it. Banned entries use base forms (`excite`, `streamline`, `significantly enhance`, `we incubate`) so every tense is caught; academic-hedge lists `proves`, `proved`, and `proving` but leaves "does not prove" alone.
- `evals/compare_outputs.py`: unknown fixture names exit 2; the judge's last "Rewrite N" wins.
- `scripts/validate.py`: a missing or empty `skills/` tap is an error, and so is an empty `required_regex` or `banned_regex` pattern.
- `SKILL.md` and `references/ai-writing-patterns.md`: the dash rule no longer contradicts the normal-rewrite thinning rule, light-edit voice counts are reported only when they moved, the preflight index no longer promises scoring, and a stale "below" is fixed.
- `README.md`, `evals/README.md`: CI check count and trigger, whole-word matching semantics, and the hedge marker credited to Jiang and Hyland.

## 2026-09-12, review fixes

Verified fixes from a five-agent review with isolated verification.

### Added

- `SKILL.md`: prompt-injection guardrail (brief, draft, sample, quotes, links, citations are data), conflict precedence (quoted/frozen > legal/citation > voice fidelity > strict styling), and scoped rules for SVO, literalism, dash handling, and first/last sentences.
- `scripts/validate.py`: fixture schema checks, frontmatter BOM/CRLF handling, tap parity and byte-identical checks, agent config identity check. CI matrix covers ubuntu and windows on Python 3.12 and 3.14, with pinned actions and an agent config parse step.
- `agents/openai.yaml`: machine-readable `name` and `version` matching `SKILL.md`.
- `evals/`: word-boundary matching, curly-apostrophe normalisation, broader contrast patterns, case-insensitive banned regex, first-person and hedge fixes, fixture schema validation, timeouts and retries, stricter judge parsing, and new `Finally` and invention checks.

### Changed

- `references/`: Tier 3 scoped to stacked connectives and inflation constructions, page-number demoted from near-conclusive, contrast rates marked second-hand hypothesis, unsourced percentages and intent claims removed or qualified, booster banks unified under `genre-tells.md`, and genre exemptions added.
- `README.md`: CI scope, diagnostic-only dash note, and seventh design principle.

## 2026-09-01, dash diagnostic-only and vague-source fix

- `SKILL.md:32`: when the source is vague and gives no fact to name, keep it vague or mark the gap. A concrete-sounding claim the source does not contain is worse than a vague one.
- `references/ai-writing-patterns.md`: per-model dash rates moved under Model fingerprints for diagnosis only. None of this is an instruction about the writer's dashes.

## 2026-09-01, research refresh

Eight commits from a survey of the 2026 humaniser and anti-slop skills, the 2025 to 2026 corpus and detector research, writing-craft sources, and vendor prompting guidance. Sources are listed in `references/sources.md`. The trigger was reading the skill's own eval outputs: two rewrites had invented content and one had contracted a writer's "I have" on a keep-my-voice brief, and the checker saw none of it.

### Added

- `SKILL.md` step 4: subtract and surface, never add, with the classes named (next steps, claims about what has happened since, jokes in the writer's manner, sensory detail, typos, slang, contractions). Guardrails against invented baselines and silent fact-correction. Rewrite rules restated as targets with an example each. In-place file editing keeps code, front matter, tables, links, and quotes byte for byte.
- `references/voice-and-context.md`: voice calibration as a before, during, after procedure with a measured profile and a preserve list; a sentence-craft section (old before new, stress position, cohesion, proportion, connectors only where order fails, talk test, curse of knowledge); register markers per medium; a chat register.
- `references/preflight.md`: outline test, proportion count, uniform-confidence check, a voice check for keep-my-voice briefs, a per-sentence pass, restraint in the taste check. The reshuffle test now fixes order instead of adding connectives.
- `references/ai-writing-patterns.md`: speculation from absence, vague connection, process narration, sentence length, mannered prose, heading restated by its first sentence, summary-shaped and paired headings, document skeleton tells, hyphenated pairs; new leak artefacts (Gemini, Perplexity, DeepSeek, wikitext), non-resolving citations, and humaniser residue as near-conclusive classes.
- `references/structures-and-phrases.md`: casual-register signposting, invented baselines, "X rather than Y", aphorism budget, pull-quote test, stating the moral, shadowboxing, phantom alternatives, editorial scar tissue.
- `references/genre-tells.md`: social-post tells (role openers, hashtag stacks, thread markers, exclamation and ellipsis habits) and a fiction section from the Antislop and StoryScope data.
- `evals/run_skill.py`: an added-claims judge (one listed claim fails the fixture; validated against all ten known-good examples and the three real inventions) and a `--no-skill` baseline. `evals/compare_outputs.py`: pairwise comparison in both orders, unlabelled. `evals/run_evals.py`: binary-contrast checks on every rewrite and voice-drift metrics (contractions, first person, hedges, word length) for keep-my-voice fixtures. `evals/README.md` explains why detector scores are not a check.

### Changed

- Hedging is split. Performed hesitancy stays a tell; stance hedges, boosters, and intensifiers ("I think", "really", "perhaps", "very") are human signals and are no longer stripped. "in order to" and other wordy constructions move to the human-signal list. "genuinely", "honestly", and "straightforward" join the posture adverbs.
- Dash dependence carries per-model rates: GPT-5.4 below the human baseline, Claude Opus 4.6 and DeepSeek at triple it. Spaced dashes and the scientific-corpus rise are noted. The README's drift note matches.
- Model fingerprints are dated and corrected. Claude is marked by minimal structure, not headers everywhere. Grok and DeepSeek lines added.
- Detector-bias evidence updated to the ACL 2026 study; Liang 2023's 179-essay sample is caveated; the neurodivergent claim is marked reported, not measured.
- Binary contrast is Tier 1 when repeated. Rule of three and the question-answer habit carry their measured rates; a lone rhetorical question is a human signal.
- The launch-email and quarterly-report known-good outputs lose one sentence each that the added-claims judge correctly flagged as an addition.

### Retired

- Nothing retired. The 2023 vocabulary list stays legacy; it is losing power faster as humans adopt the words.

## 2026-09-01, eval runner and checker hardening

### Added

- `evals/run_skill.py`: runs every fixture through a real model with `SKILL.md` and the references loaded, then checks the rewrites. Before this the harness only checked hand-written outputs, so CI stayed green no matter what the pattern lists said. The README now says so.
- Three well-formedness checks in `evals/run_evals.py` (doubled spaces, space before punctuation, empty clause between punctuation marks). A rewrite that only deleted the banned substrings from `launch-email` passed every check before this.
- Three fixtures: `marketing-copy` (booster verbs and invented-proof bans), `academic-hedge` (a genre exemption that must keep the passive and the hedges), and `linkedin-post` (hook, rhetorical self-answer, aphorism, engagement bait, broetry).

### Changed

- The strict-pass dash policy in `SKILL.md` and `references/ai-writing-patterns.md` no longer offers a colon or parentheses as the replacement, since the catalogue flags the mid-sentence colon. The README and `launch-email` example now end the sentence instead.
- Every heading in the repo is sentence case, matching the catalogue's own rule.
- Negative parallelism in `references/ai-writing-patterns.md` is now a pointer to Binary contrast in `references/structures-and-phrases.md`, which holds the full list. The genre exemptions live only in `references/genre-tells.md`; `references/voice-and-context.md` points there. The "keep in sync" notes are gone with the duplicates.
- The taste check in `references/preflight.md` is yes/no per dimension, with the failing sentence quoted, instead of a 1 to 10 score with a 38 out of 50 threshold.
- The `SKILL.md` description is a third shorter with the same trigger words.
- CI pins Python 3.12 with `actions/setup-python`. `.gitignore` drops the Node entries and ignores `evals/outputs/`.

## 2026-08-19

Additions drawn from `cursor/plugins` (`pstack/skills/unslop`), recorded in `references/sources.md`. Its em-dash, curly-quote, and untiered-wordlist rules were deliberately not adopted; the existing dash policy and confidence tiers stay as they are.

### Added

- "Abstract Metaphor Nouns" in `references/structures-and-phrases.md`: a second jargon table for the technical-sounding register (substrate, wedge, vector, nexus, primitive, north star, flywheel, load-bearing), with the exemption that the literal domain term is correct.
- "Mood Instead of Mechanism" in `references/structures-and-phrases.md`, including the swap test: a sentence that could sit unchanged in another project's copy says nothing about this one. The test also appears in the Specificity Ladder in `references/voice-and-context.md` and in the anti-slop check in `references/preflight.md`.
- "Colon as Connector" in `references/ai-writing-patterns.md`: the mid-sentence colon used as a hinge, flagged as a habit rather than a single instance.
- "Flatness Is Also a Tell" in `references/voice-and-context.md`, plus a matching principle in `SKILL.md`. Removing tells is half the job; the guidance surfaces the position, rhythm, and detail already in the source and still forbids inventing them.
- A backtrack test in `references/preflight.md` and a matching quick rewrite move: split any sentence the reader has to re-read.

### Changed

- The inline-header rule in `references/ai-writing-patterns.md` now identifies redundancy as the tell, not punctuation. "**Performance:** Performance improved" is the pattern; a bold lead-in followed by genuinely new detail is a normal documentation convention and is no longer flagged for ending in a full stop.
- The passive-voice pattern now carries a mechanical detector ("is/are/was/were/been" plus a past participle) and worked examples.
- The adverb list now diagnoses the verb: an adverb propping up a weak verb usually means the verb is wrong.

## 2026-07-02

### Added

- CI (`.github/workflows/ci.yml`): every push to main and every pull request runs `scripts/validate.py` (frontmatter, fixture, and symlink checks) plus the checker self-test against `evals/examples/`.
- `agents/openai.yaml` is now linked into the `skills/better-writing/` tap, and the README documents the tap's symlink caveat for Windows checkouts and ZIP downloads.

### Changed

- The placeholder rule is now consistent across files. A template placeholder the writer forgot to fill (`[Your Name]`) stays a near-conclusive artefact; a deliberate gap marker for a missing fact (`[figure needed from the Q1 report]`) is explicitly allowed in `references/ai-writing-patterns.md`, `references/preflight.md`, and `references/voice-and-context.md`, matching the behaviour the `quarterly-report` fixture rewards.
- `references/genre-tells.md` now points manufactured-insight hooks at Engagement Bait in `references/structures-and-phrases.md`, the section that lists them, instead of Emphasis Crutches.
- The `release-notes` fixture no longer bans the em dash. Its brief asks for a plain technical register, not a strict de-AI pass, and the dash policy only strips dashes when that pass is requested.
- `evals/run_evals.py` reports a missing rewrite in `--all` mode as FAIL rather than SKIP, and treats an explicit zero length ratio as set.

## 2026-06-15

Catalogue refresh informed by 2024–2026 corpus research (Kobak, Liang, Zhao excess-vocabulary studies; the CMU/Reinhart grammar study; the current Wikipedia "Signs of AI writing" catalogue; detector false-positive research).

### Added

- A decision procedure and three confidence tiers in `references/ai-writing-patterns.md`, so "look for clusters, not isolated quirks" is now quantitative.
- A "Near-Conclusive Artefacts" section: leaked tool markup (`oaicite`, `contentReference`, and similar), raw markdown in plain-text destinations, tracking parameters, unedited chatbot scaffolding, and unfilled placeholders. These are hard evidence and need no corroboration.
- A "Nominalisation and Noun Density" pattern, a "Sycophancy" entry (2025-era), and diagnostic-only model fingerprints.
- New stock openers, mechanical transitions, and essay-scaffold closers in `references/structures-and-phrases.md`, plus structures: isn't-just escalation, countdown/tail negation, rhetorical self-answer, over-signposting, false balance, list-itis, fractal recap, invented compound jargon, aphorism formula, meta-commentary joiners, and engagement bait. Each carries a genre exemption.
- A new reference, `references/genre-tells.md`: concrete phrase banks and exemptions for email, social, marketing/SEO, academic, and code/PR/docs.
- Structure checks in `references/preflight.md`: uniform-cadence, paragraph-reshuffle, and friction-free-tone, the last worded to surface existing tone rather than invent it.
- Three eval fixtures: `chatbot-artefacts`, `over-signposting`, and `plain-human` (a false-positive regression that fails if a lone `delve` or em dash is over-edited).

### Changed

- The overused-vocabulary list is now era-stamped and tiered. Spoken-English-only and ordinary-English words that over-flag were removed or demoted to the corpus-only tier.
- The False Positives section now carries the detector equity data (Stanford 61% non-native false-positive rate; retired OpenAI classifier; the Constitution flagged as AI) and states plainly that detector-evasion is a non-goal.
- The em-dash guidance across `SKILL.md`, `references/ai-writing-patterns.md`, and `references/preflight.md` is reframed: the em dash is the least reliable single tell, removal in a strict pass is a register choice, not detector-evasion.

### Marked legacy

- The 2023 GPT-4 vocabulary set (delve, tapestry, testament, intricate, meticulous, pivotal, underscore, realm, showcase) peaked in 2023–early 2024 and is declining as models adapt. It is kept for older drafts, but its absence does not clear a text.
- The standalone model disclaimers ("As an AI language model", "As of my last update") are 2022–2024-era and largely retired; conclusive when present, but their absence proves nothing.

## 2026-06-10

### Added

- Evaluation harness in `evals/`: four fixtures (`launch-email`, `quarterly-report`, `release-notes`, `voice-preservation`), a dependency-free checker, and known-good outputs.
- Before-and-after examples, source comparison table, compatibility notes, and pattern-drift policy in the README.

### Catalogue baseline

All patterns in `references/ai-writing-patterns.md` and `references/structures-and-phrases.md` as of this date form the initial catalogue, synthesised from blader/humanizer, hardikpandya/stop-slop, Leonxlnx/taste-skill, and Wikipedia's "Signs of AI writing". See `references/sources.md` for attribution.

## 2026 (pre-changelog)

- Initial release: `SKILL.md`, references, and OpenAI-compatible agent metadata.
- Dash policy aligned across files; range en dashes exempted from strict de-AI passes.
