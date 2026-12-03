# Instinct skills

A registry of Agent Skills that other people publish on GitHub, checked and judged, so a task can borrow the best available playbook instead of improvising one.

Everything lives in [REGISTRY.md](REGISTRY.md): the collections worth keeping, how a single skill is fetched and used, how to pick one for a task, what makes a skill worth following, and the ones that were checked and dropped.

## The rule

**Say the skill's name out loud, together with the task, every time a skill is used, and say where it came from.**

> I'm using the frontend-design skill from anthropics/skills on this.

Say it when the skill starts, in the same message as the first real update. One line, plain language. Nobody should have to guess which playbook is running.

## How to use one

1. Open [REGISTRY.md](REGISTRY.md) and find the collection that covers the task.
2. Read that skill's `SKILL.md` in full before the first command. The gotchas are at the end for a reason: they are what broke for someone else.
3. Say the name and the source out loud.
4. Follow it, but the live box wins over the text. When they disagree, do what works, then note the divergence in the report.
5. Finish against the skill's own definition of done. If you cannot reach it, say which step failed and paste the error.

## Adding an entry

Open the repo, read one skill end to end, check stars, last push and license, then add one line to the registry with the date you looked. A number in a pitch is not evidence; a command that runs is.

## History

Earlier commits of this repo hold eight playbooks written from this account's own work (Windows Rust cross-builds, headless GUI proof, Wine, the GitHub CLI, Arabic UI localization, APK repack, Codespaces, Remotion). They were removed from the tree on Dec 3, 2026 and are still readable in the log.
