---
name: wine-windows-apps
description: Use when a Windows .exe has to run on Linux (Codespace, container) so it can be seen and clicked, not just built. Covers install, prefixes, pairing with Xvfb, and the Direct3D / DirectComposition environment flags.
announce: I'm using the Wine for Windows apps skill on this.
---

# Wine for Windows apps

**Announce it:** "I'm using the Wine for Windows apps skill on this."

Wine is not Windows. It is a translator: good enough to open a window, click a menu and take a screenshot; not proof the app works on a real Windows machine.

## Install, after checking disk

    df -h /
    sudo apt-get install -y wine64      # ~1.2 GB with dependencies
    wine --version

A 32-bit exe also needs `sudo dpkg --add-architecture i386 && sudo apt-get update && sudo apt-get install -y wine32`.

## Keep the prefix out of the repo

    export WINEPREFIX="$HOME/.wine-rf"
    export WINEDEBUG=-all
    wineboot -u            # first run creates the prefix, about a minute

## Run it on a virtual display

    xvfb-run -a -s "-screen 0 1440x900x24" wine /path/to/app.exe

Or reuse an Xvfb from the headless-gui-proof skill (`DISPLAY=:99`) and drive it with xdotool and `import`.

## GPU apps: the part that breaks

GPUI and other Direct3D 11 apps draw through DirectComposition, which Wine does not fully implement. In order:

1. `GPUI_DISABLE_DIRECT_COMPOSITION=1 wine app.exe`
2. Force Wine's own D3D: `WINEDLLOVERRIDES="d3d11=b;dxgi=b" wine app.exe`
3. Software GL: `LIBGL_ALWAYS_SOFTWARE=1`
4. DXVK over Vulkan when wined3d cannot do D3D11.

    GPUI_DISABLE_DIRECT_COMPOSITION=1 WINEDLLOVERRIDES="d3d11=b;dxgi=b" \
      LIBGL_ALWAYS_SOFTWARE=1 wine app.exe > /tmp/wine.log 2>&1

Read `/tmp/wine.log`. Missing DLL errors are usually a prefix or architecture mismatch, not a bug in the app.

## Gotchas

- A velopack `.msi` installs with `wine msiexec /i setup.msi`; a portable `.exe` is easier and preferred for a screenshot.
- Wine needs disk as much as the build does. Prune cargo caches before installing it.
- Wine's window title may differ from the app name; find it with `wmctrl -l` rather than guessing.
- If the window never appears and the log is clean, that is usually the compositor path, not the app: try step 1 and 4 before concluding anything.

## Done looks like

An app window inside a PNG you opened yourself, plus the exact command line and environment that produced it, in the report.

## Not verified

The rustyfiles Wine attempt on the Codespace was cut before a screenshot existed. These flags are the route, not a proven result for that app. Say that plainly instead of implying it was seen working.
