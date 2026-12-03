# Public skills registry

Skills other people publish, checked on Dec 3, 2026, so a task can borrow a better playbook than we have. Where an entry says "our own notes", it means the account's own playbooks that used to live in this repo and are still readable in the git history before commit b5f57d9.

Rule for using one: say its name and where it came from, out loud, before the first command.

> I'm using the frontend-design skill from anthropics/skills on this.

## How a published skill is fetched

1. The CLI (the common route):

       npx skills add <owner>/<repo>
       npx skills add <owner>/<repo> --skill <name>
       npx skills add <owner>/<repo>@v1.2.3 --skill <name>   # pin a tag

   That is `vercel-labs/skills` (42k stars, pushed Dec 3, 2026). It detects installed agents and puts the skill where they read it. Needs Node >= 22.20; older Node fails.
2. By hand: open the `SKILL.md`, read it, copy the skill directory. The format is the Agent Skills spec at https://agentskills.io/specification: YAML frontmatter with `name` (max 64, lowercase letters, digits, hyphens) and `description` (max 1024, says what it does and when to use it), then Markdown. Optional `license`, `compatibility`, `metadata`, `allowed-tools`.
3. Vendor route: Remotion documents `npx remotion skills add` inside a Remotion project, and `gh skill install remotion-dev/skills` outside one (https://www.remotion.dev/docs/agents/skills).

Installing is not vetting. Read the SKILL.md before running any command it gives.

## Collections worth keeping

Stars and last push read from the GitHub API on Dec 3, 2026.

| Collection | What it is | Why it is on the list |
| --- | --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) 204k, active today | 20 skills: frontend-design, canvas-design, brand-guidelines, theme-factory, doc-coauthoring, docx/pdf/pptx/xlsx, mcp-builder, skill-creator, webapp-testing, web-artifacts-builder, slack-gif-creator | The reference library for the format, and `frontend-design` is the best design writing I read: it names the AI tells (cream background, warm serif, single accent word in italic, 01/02/03 markers) and refuses the templated default. Read it in full before building any UI. |
| [obra/superpowers](https://github.com/obra/superpowers) 332k, Nov 28 | A development methodology as 16 skills: brainstorming, writing-plans, TDD, systematic-debugging, subagent-driven-development, requesting and receiving code review, verification-before-completion, using-git-worktrees, finishing-a-development-branch | For "build or change software properly" tasks, not domain facts. Install steps for 15+ agents in its README. |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) 121k, Apache-2.0, active today | Design vocabulary: `polish`, `bolder`, `critique`, `audit`, 62 deterministic slop rules, PRODUCT.md and DESIGN.md context files, `npx impeccable install` | Strongest on interfaces that already exist: point it at a page and iterate. The critique output ranks findings P0 to P3. |
| [openai/skills](https://github.com/openai/skills) 29k, Oct 28 | Codex catalog. `.curated/` has playwright, playwright-interactive, gh-fix-ci, gh-address-comments, a figma set, security-best-practices, security-threat-model, pdf, speech, transcribe, notion, linear, sentry, cloudflare/netlify/vercel deploy, winui-app | Small, clean, each one a real procedure with prerequisites. Good source for CI and browser work. |
| [google/skills](https://github.com/google/skills) 25k, Apache-2.0, active today | Agent Skills for Google products: ads, analytics, cloud, developers, identity, platform-devices | Use when the task touches a Google API rather than guessing at it. |
| [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) 16k, Apache-2.0, Nov 30 | The Playwright CLI, with `skills/playwright-cli/SKILL.md` beside it | The one to read when a task needs real browser clicks and screenshots (the account's own notes in history cover the desktop case). |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) 8.6k, Dec 2 | Official Remotion skills: best-practices, create, markup, studio, render | Pairs with the account's own Remotion notes in the history: theirs knows Remotion, those know this account's renderer and Arabic rules. |
| [leonardomso/rust-skills](https://github.com/leonardomso/rust-skills) 789, MIT, Nov 26 | 268 Rust rules in 26 categories, current for Rust 1.100 / 2024 edition | Directly useful for the rustyfiles work. `npx skills add leonardomso/rust-skills`, Node >= 22.20. |
| [SimoneAvogadro/android-reverse-engineering-skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) 8.8k, Apache-2.0, Oct 12 | Decompile and inspect Android apps, packaged as a plugin with a decompile command and a skill | Only inside the boundary set in the account's own APK notes in the history: his own phone, offline single-player, never paid, licensed, online or multiplayer. |
| [halimabobaker/arabic-rtl-skill](https://github.com/halimabobaker/arabic-rtl-skill) 4, MIT, Nov 7 | One SKILL.md plus six references: web, flutter, native, numbers-dates, copy, search | Tiny and new, and the best Arabic/RTL writing I found: logical `start`/`end` only, an explicit mirror / do-not-mirror list, letter-spacing 0, six plural forms, 3-decimal currencies, Arabic-Indic digit input normalized to ASCII before validation. Use it with the account's own localization notes in the history, which know the rustyfiles internals it cannot. |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) 38k, Nov 29 | An index of 1500+ skills, claims hand-picked rather than generated | A place to search when nothing above fits. Verify the underlying repo before using anything from it. |
| [skills.sh](https://skills.sh) | The directory and install leaderboard behind the `npx skills` CLI | The only aggregator site I would use, because it is wired to the CLI. |

## Checked and dropped

- `travisvn/awesome-claude-skills` (16k): last push Apr 28, 2026. A stale index.
- `ComposioHQ/awesome-claude-skills` (81k): last push Sep 18, 2026. Large but going cold.
- Bulk skill repos, for example `j4flmao/agent-skills` (587 skills, 47 stars, 63 MB) and `Quegenx/agent-skills` (148 skills, 14 stars). I did not read their files; I dropped them on the pattern: the count is the pitch, the author is not identifiable, and nothing in the description says a single concrete thing. Treat volume as a warning, not a feature.
- Aggregator sites that advertise tens of thousands of skills (skillsclaude.org, cultofclaude.com, skillbundle.dev): scraped listings, no authorship, no way to see what a skill actually does before installing.

## Selection process

1. **The account's own notes first** when the task is something this account has already done. The playbooks in the history hold facts no public skill has: his Codespace limits, the rustyfiles i18n internals, the disk numbers, the exact failure signatures.
2. **Then the domain collection** above. If nothing fits, search an index (VoltAgent, skills.sh) and open the candidate.
3. **What makes a skill worth following:**
   - It says when not to use it.
   - It gives real commands, real paths or real API names, not adjectives.
   - It names a failure it has actually hit, with what it looked like.
   - It defines what done looks like.
   - It is maintained: last push within about three months, or the domain is stable enough not to matter.
   - The author is identifiable, an org or a product team, or the content stands on its own without one.
   - The license allows the use.
4. **Red flags:** hundreds of skills in one repo, no commits in months, a number in the pitch instead of a use case, no license, examples that call functions that do not exist.
5. **When the best published skill is only partly right:** keep its procedure, replace the environment-specific parts with what is true here (paths, versions, our boxes), record the repo plus the tag or commit you read, and add a "not verified here" line for anything you did not run. Do not edit the upstream copy; note the divergence in the report.
6. **Say it out loud:** the skill's name and its source, in the same line as the task.

## Adding an entry

Open the repo, read one skill end to end, check stars, last push and license, then add one line. Record the date you looked, because every number here goes stale.
