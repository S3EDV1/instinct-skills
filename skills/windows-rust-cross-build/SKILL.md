---
name: windows-rust-cross-build
description: Use when a Windows-only Rust app has to be built from a Linux box (Codespace, container, CI) and the result has to be a real .exe. Covers mingw-w64, the cargo flags that survive a 2-core machine, long builds in tmux, disk budgeting and resizing the machine.
announce: I'm using the Windows Rust cross-build skill on this.
---

# Windows Rust cross-build

**Announce it:** "I'm using the Windows Rust cross-build skill on this."

## First, know why it is Windows-only

Open `Cargo.toml`, `.cargo/config.toml` and the crate list before promising anything. Real example, rustyfiles (`S3EDV1/rustyfiles-ar`, fork of `gelenmedya/rustyfiles`):

- `crates/rf-app` needs the `windows` crate, `rf-win`, `velopack` and `gpui-pre-windows` (DirectWrite + Direct3D 11).
- `.cargo/config.toml` sets MSVC targets only.
- The macOS app is Swift and needs Xcode.
- CI builds on `windows-latest`.

That means cross-compiling is not a flag: you are changing the target ABI and the linker under a crate stack written against MSVC libs. Expect the failure at link time in DirectWrite / D3D11 / DirectComposition, not at `cargo check`.

If the user has a Windows PC or a real Windows runner, that is the honest first choice. Cross-compiling is the fallback when Linux is all you have.

## Setup

    sudo apt-get update && sudo apt-get install -y mingw-w64 clang
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
    source "$HOME/.cargo/env"
    rustup target add x86_64-pc-windows-gnu

## The build command

    CARGO_PROFILE_DEV_OPT_LEVEL=0 CARGO_PROFILE_DEV_DEBUG=0 CARGO_PROFILE_DEV_INCREMENTAL=false \
      cargo build --target x86_64-pc-windows-gnu -p rf-app --bin rustyfiles -j 2

Why each flag:

- `OPT_LEVEL=0` - the workspace's dev profile was `opt-level = 2`. Dropping to 0 is the single biggest time saving on a small box.
- `DEBUG=0` - debug info is most of the target directory. This is a disk saving, not a speed one.
- `INCREMENTAL=false` - saves disk and memory; useless anyway for a one-shot build.
- `-j 2` on a 2-core box. `-j 8` on 2 cores only adds memory pressure and swap.

## Run it inside tmux, never in a bare ssh command

    tmux new-session -d -s build 'cd ~/rf && CARGO_PROFILE_DEV_OPT_LEVEL=0 CARGO_PROFILE_DEV_DEBUG=0 \
      cargo build --target x86_64-pc-windows-gnu -p rf-app --bin rustyfiles -j 2 \
      > ~/build.log 2>&1; echo EXIT=$? >> ~/build.log'
    tmux ls
    tail -f ~/build.log

**Gotcha, real:** the first attempt compiled 191 crates and then rustc on `windows` 0.62.2 was killed with **SIGTERM**. Not OOM: 5.4 GB was free right after and `dmesg` had no OOM kill. The ssh session teardown took the process group even under `setsid nohup`. Under tmux it survived. If a build dies at a random crate with SIGTERM, suspect the session, not the code.

## Disk is the other wall

A 32 GB Codespace volume is mostly image. Real numbers: 3-4 GB free after cloning.

    df -h /
    du -sh target ~/.cargo ~/rf

Before installing Wine (~1.2 GB) prune the cargo caches you no longer need:

    rm -rf ~/.cargo/registry/cache/*

Keep `~/.cargo/registry/src` (already extracted, still needed for builds). `cargo clean` wipes hours of work; do not run it to make room.

## Time, said honestly

~600 crates on 2 cores is 1.5 to 2 hours. The repo's own crates (`rf-app`, `rf-win`, the gpui fork with its HLSL) compile **last**, so a mingw-only failure appears at the very end, after all that time. Say the number up front; do not promise minutes for a compile.

## More cores

    gh codespace edit -c NAME -m standardLinux32gb   # 4 cores / 16 GB

A machine change restarts the container. Move the work into `/workspaces` first so the resize cannot lose it:

    mv ~/rf /workspaces/rf

Then verify the registry and `target/` are still there, and restart with `-j "$(nproc)"`.

## Done looks like

- `target/x86_64-pc-windows-gnu/debug/rustyfiles.exe` exists and `file` says `PE32+`.
- You ran that exe (see the wine-windows-apps and headless-gui-proof skills) and looked at a screenshot.
- A compiled exe nobody opened is not done.

## Not verified

This route never produced a linked exe for rustyfiles on the Codespace: the build was still compiling when the run was cut. velopack, `rustdecoder` / `rf-player` and the D3D11/DirectComposition link are the expected failure points under mingw. Never report a successful cross-build you have not seen link.
