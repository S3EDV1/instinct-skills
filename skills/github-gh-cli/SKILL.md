---
name: github-gh-cli
description: Use for any GitHub work on the user's account - creating repos, forking, branches, PRs, releases, artifacts, Codespace control. Covers the token from the vault, the fork-versus-branch rule, and never touching main.
announce: I'm using the GitHub CLI skill on this.
---

# GitHub work with the gh CLI

**Announce it:** "I'm using the GitHub CLI skill on this."

Account: `S3EDV1` (free plan). The `gh` CLI is installed in the workspace box and reaches the network there.

## Token

    tools vault write-file --name "<github-token-entry>" --key password --return-channel <channel>
    # returns a path; the file appears in the workspace box, mode 600
    export GH_TOKEN=$(cat <path>)
    gh api user --jq .login

There is a second backup token entry if the first is revoked; the exact entry names live in the vault, not here. Never echo the token, never put it in a URL you print, never commit it, and delete the file when the job is done.

When git itself needs the token:

    printf '#!/bin/sh\ncat %s\n' "$TOKEN_PATH" > /tmp/askpass.sh
    chmod 700 /tmp/askpass.sh
    GIT_ASKPASS=/tmp/askpass.sh git push https://github.com/<owner>/<repo>.git main
    rm -f /tmp/askpass.sh

`GIT_ASKPASS` is called for both the username and the password prompt; returning the token for both is what makes GitHub accept it. `git remote add` has been blocked by policy before, so pushing with the explicit URL is the reliable form.

## The rules on his account

- **Nothing on main** of a repo he did not ask you to change. Work on a branch.
- A **fork** is for changes that may go upstream (his `rustyfiles-ar` fork of `gelenmedya/rustyfiles`, branches `ar-fix` and `arabic-language`). A **branch** in his own repo is for his own work.
- **Push only what he approved.** A local commit is not a push, and a push is not a deploy.
- **Never add a CI workflow** to his repo without his explicit yes. It spends his Actions minutes.
- **Private unless he says otherwise:** `gh repo create NAME --private --description "..."`.

## Common commands

    gh repo list S3EDV1 --limit 40 --json name,visibility,isFork,updatedAt
    gh repo create NAME --private --description "..."
    gh repo fork owner/repo --clone
    gh pr create --title "..." --body-file /tmp/body.md
    gh run list --limit 5
    gh run download <run-id>
    gh release create v1.0.0 ./dist/file.zip --notes-file /tmp/notes.md
    gh api repos/OWNER/REPO/contents/PATH --jq '.[].name'

Reading a file out of a repo without cloning:

    gh api "repos/S3EDV1/rustyfiles-ar/contents/crates/rf-app/src/i18n.rs?ref=ar-fix" --jq .content | base64 -d

## Done looks like

The URL of the thing you created or changed (repo, branch, PR, release), plus a `gh api` read-back showing the state you claim. "Pushed" with no URL is not done.
