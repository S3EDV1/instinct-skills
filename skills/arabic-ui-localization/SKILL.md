---
name: arabic-ui-localization
description: Use when an app needs Arabic - adding an ar locale, making it appear in the language picker, drawing it right to left, and proving the translation really loads. Written from the rustyfiles i18n work.
announce: I'm using the Arabic UI localization skill on this.
---

# Arabic UI localization

**Announce it:** "I'm using the Arabic UI localization skill on this."

## Step 0: find out how the app stores languages

Compiled in, or read from disk at runtime? This decides everything. If the list is an enum and the locale files are embedded at build time, dropping `ar.json` into an installed copy does nothing.

Real example, rustyfiles:

- Locales live in `crates/rf-app/locales/<code>.json`, embedded at build time through `build.rs`. `ar.json` already exists with real Arabic values.
- A key's id is the FNV-1a 32-bit hash of the Turkish source string, in hex (`"29b4f21c": "النص المراد البحث عنه"`). `locales/_source.json` lists every key with its id.
- `scripts/i18n_check.py` validates the files; `i18n_merge.py`, `i18n_source.py`, `i18n_audit.py`, `i18n_todo.py` do the rest of the cycle.
- The picker is `Lang::all()` in `crates/rf-app/src/i18n.rs`: Turkish, English, then every locale file sorted by native name, **minus** anything where `is_rtl()` is true.
- On Windows the OS tag goes through `match_tag`, where `"he" | "iw" | "fa" => Lang::En`.

So "Arabic is not offered" is usually two small gates, not a missing translation.

## Step 1: make it selectable

1. Check the translation is real: open `locales/ar.json` and confirm values are Arabic, not copied English.
2. Remove `ar` from the RTL exclusion list (in rustyfiles, `const RTL: &[&str] = &["he-IL", "fa-IR"];` - Arabic was moved out and the doc comment updated to say why).
3. Fix `match_tag` so `ar` and `ar-SA` resolve to the Arabic locale instead of falling into the English arm.
4. Update the test that asserted the old behavior (`codes_round_trip_and_windows_tags_match` asserted `!is_rtl()` for Arabic). State the new intent in the test instead of deleting the assertion.

## Step 2: draw it right to left

GPUI has no bidi layout in this app, so the fix is isolation at the string level, not a layout property:

- Wrap the string in U+2067 (RLI) ... U+2069 (PDI).
- `rtl::display_text` isolates only when the **first strong character** is RTL. That leaves mixed strings unprotected: `"1,000 ملف"`, `"(بلا عنوان)"`.
- `rtl::isolate` covers any string containing RTL characters, which is the one to use for counts, units and parentheses.
- Arrow keys in a text input must follow **visual** direction, not logical (see `rtl.rs`, `VisualDirection`).

The interface itself is not mirrored. Strings read right to left, the layout stays left to right. Say that in the report instead of implying full RTL support.

## Step 3: prove it loads

    cargo test -p rf-app            # the i18n tests build the real locale tables
    python3 scripts/i18n_check.py   # key coverage against _source.json
    # then run the app and look: Settings > General > Language > العربية

A test passing is not a screenshot. The screenshot is the proof (see the headless-gui-proof skill).

## Gotchas

- Mixed-direction text is where it goes wrong: a number plus Arabic reorders unless the whole run is isolated. Test with a count, a date and a parenthesised label.
- Latin inside Arabic ("Remotion · Piper") is fine when the run is isolated; unisolated it drifts.
- Never split Arabic words into letters and never add letter-spacing for an animation.
- Changing a test is a decision, not a formality: the diff should say why the old assertion is now wrong.
- If the locale list is compiled in, the only honest routes are a build or a released binary with the fix. There is no "drop a file in" shortcut; say so instead of trying one.

## Done looks like

Arabic appears in the language picker, a screenshot shows Arabic selected and drawn right to left, the i18n tests pass, and the report says what is translated and what is still not mirrored.
