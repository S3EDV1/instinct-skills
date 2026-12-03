---
name: headless-gui-proof
description: Use when a GUI app has to be shown working and there is no screen: Xvfb for a display, xdotool to click, ImageMagick to capture, and the rule that no screenshot means no claim of success.
announce: I'm using the headless GUI proof skill on this.
---

# Headless GUI proof

**Announce it:** "I'm using the headless GUI proof skill on this."

## Setup

    sudo apt-get install -y xvfb xdotool imagemagick wmctrl
    Xvfb :99 -screen 0 1440x900x24 &
    export DISPLAY=:99

A Codespace image already has all of these; check before installing anything.

## Start the app, then wait for a window

    LIBGL_ALWAYS_SOFTWARE=1 ./app > /tmp/app.log 2>&1 &
    xdotool search --sync --onlyvisible --name 'rustyfiles'
    wmctrl -l            # what is actually mapped
    tail -20 /tmp/app.log

If `wmctrl -l` is empty, no window exists yet. Do not screenshot a black root and call it a UI.

## Capture

    import -window root /tmp/shot-01-open.png

`import -window root` grabs the whole virtual screen, so set the screen size to something the app's minimum window fits in.

## The click-then-screenshot protocol

One action, one screenshot, numbered. Never batch three clicks and take one picture at the end: you cannot tell which click did what.

    xdotool mousemove 700 120 click 1; sleep 1; import -window root /tmp/shot-02-settings.png
    xdotool mousemove 240 300 click 1; sleep 1; import -window root /tmp/shot-03-language.png

Keyboard for menus and pickers:

    xdotool key --clearmodifiers ctrl+comma
    xdotool key --clearmodifiers Down Down Return

## Look at every image yourself

Open each PNG and check it shows the state you are about to describe. A blank or black frame means the app never mapped a surface (see the wine-windows-apps skill for the GPU cases), not that the feature is missing.

## Gotchas

- Software GL: GPU apps under Xvfb need `LIBGL_ALWAYS_SOFTWARE=1` (Mesa llvmpipe), and DirectComposition has no Linux equivalent at all.
- `xdotool search` returns ids even for windows that are not mapped; add `--onlyvisible`.
- Sleep after a click. 0.5 to 1 s is enough for a local app, more if it is drawing through Wine.
- Screen coordinates depend on the screen size you chose in `Xvfb -screen`. Fix the size first, then pick coordinates.

## Done looks like

PNGs you have opened, one per claim, each showing the exact state you describe, attached to the report. If you have no image, you have no claim.
