---
name: codespace-provisioning
description: Use when work needs a real Linux box with network for hours - creating, starting, resizing and stopping a GitHub Codespace, and knowing what survives a restart.
announce: I'm using the Codespace provisioning skill on this.
---

# Codespace provisioning

**Announce it:** "I'm using the Codespace provisioning skill on this."

    gh codespace list
    gh codespace create -R owner/repo -m standardLinux32gb --idle-timeout 30m --retention-period 72h
    gh codespace start -c NAME
    gh codespace ssh -c NAME -- 'nproc; free -g; df -h /'
    gh codespace edit -c NAME -m standardLinux32gb
    gh codespace stop -c NAME
    gh codespace delete -c NAME      # destroys the volume

The token: see the github-gh-cli skill. `gh codespace ssh -c NAME -- 'command'` is how you run anything there.

## What this account actually gets

- Ubuntu 22.04, 2 cores, 7 GB RAM, 32 GB volume with **3-4 GB free** after a clone. `standardLinux32gb` is 4 cores / 16 GB.
- Xvfb, xdotool and ImageMagick are preinstalled. No cargo, no mingw, no wine.
- Passwordless `sudo`. `/dev/kvm` exists but is root-only: `sudo chmod 666 /dev/kvm`.
- One Codespace per repo by default; it is named after the repo (`<codespace-name>` for `S3EDV1/Remotion-MCP`).

## What survives

| Action | Volume (`/workspaces`, `$HOME`) | Running processes |
| --- | --- | --- |
| stop / start | survives | gone |
| machine resize | survives, container restarts | gone |
| delete | destroyed | gone |
| idle timeout stop | survives | gone |

So: long jobs go in `tmux`, and anything expensive goes in `/workspaces` before a resize.

    tmux new-session -d -s job 'cd /workspaces/work && ./long.sh > ~/job.log 2>&1; echo EXIT=$? >> ~/job.log'

## Cost

Free-plan minutes are billed as cores x time: 2 cores for 2 hours is 4 core-hours. The idle timeout stops the box, but stop it yourself the moment the job is done. Check usage before a long run:

    gh api /users/S3EDV1/settings/billing/usage

## Gotchas

- **Stop is not delete.** A stopped Codespace is still there and restarts with its disk intact; that is the difference between losing two hours of work and not.
- **The ssh session owns the process group.** A build under `setsid nohup` still died with SIGTERM when the session closed. tmux is the only reliable form.
- **Disk, not CPU, ends runs.** 32 GB sounds like a lot and is not: the image takes most of it.
- A Codespace left running after a report is money spent for nothing.

## Done looks like

The box answers over `gh codespace ssh`, the work ran inside tmux, and the Codespace is stopped (or the user has agreed to leave it running).
