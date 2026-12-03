# Instinct skills

Skills this assistant reads before a task, and follows. One directory per skill, one `SKILL.md` inside.

Written from real work on this account (Nov 12 - Dec 3, 2026), not from generic advice. Where a step was never actually completed, the skill says so instead of sounding confident.

## The rule

**Say the skill's name out loud, together with the task, every time a skill is used.**

> I'm using the Arabic UI localization skill on this.

Say it when the skill starts, in the same message as the first real update. One line, plain language. The user should never have to guess which playbook is running.

Each skill's name is written to read naturally in that sentence, so use the name as it appears in the skill's `name:` field, not the directory name.

## Index

| Skill | Use it when |
| --- | --- |
| [windows-rust-cross-build](skills/windows-rust-cross-build/SKILL.md) | A Windows-only Rust app has to be built from a Linux box and the result has to be a real `.exe`. |
| [headless-gui-proof](skills/headless-gui-proof/SKILL.md) | A GUI app has to be shown working and there is no screen: virtual display, synthetic clicks, screenshots. |
| [wine-windows-apps](skills/wine-windows-apps/SKILL.md) | A Windows `.exe` has to run on Linux so it can be seen and clicked, not just built. |
| [github-gh-cli](skills/github-gh-cli/SKILL.md) | Any GitHub work on the user's account: repos, forks, branches, PRs, releases, artifacts, Codespaces. |
| [arabic-ui-localization](skills/arabic-ui-localization/SKILL.md) | An app needs Arabic: locale file, the language picker, RTL drawing, and proof the translation loads. |
| [apk-repack-sign](skills/apk-repack-sign/SKILL.md) | An Android APK needs a translation or a small change: decode, edit, rebuild, sign, install. |
| [codespace-provisioning](skills/codespace-provisioning/SKILL.md) | Work needs a real Linux box with network for hours: create, start, resize, stop, and what survives. |
| [remotion-arabic-video](skills/remotion-arabic-video/SKILL.md) | Making an Arabic video with the Remotion-MCP renderer: timeline, voice, render, frame checks. |

Public skills by other people, checked and judged, live in [REGISTRY.md](REGISTRY.md): the collections worth keeping, how to install one, and how to pick one for a task.

## How to use one

1. Read the whole `SKILL.md` before the first command. The gotchas are at the end for a reason: they are what broke last time.
2. Say the name and the task out loud.
3. Follow the steps. When the live box disagrees with the skill, the box wins: do what works, then fix the skill.
4. Finish against that skill's "Done looks like". If you cannot reach it, say which step failed and paste the error.

## Adding a skill

Add it when the same kind of work happens twice, or when something broke in a way that cost real time. Keep it short, keep the commands real, and put the failure in "Gotchas" with what it looked like. A skill that says "be careful" is worthless; a skill that says "this died with SIGTERM and here is why" is worth keeping.
