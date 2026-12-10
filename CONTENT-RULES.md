# Rules for writing this manual

This file is not published, because MkDocs builds only `docs/`. Read it before
editing any page, and that includes AI agents. Then run an adversarial review of
the change against these rules.

## Ground truth

The facts come from the production S2 schematic, as an internal reference in the
dossant-llc monorepo: `projects/recap/docs/s2-signal-path.md`. The support doctrine
is `projects/recap/RECAP_SUPPORT_AGENT.md`. If a page disagrees with either one, the
page is wrong. Facts that matter for customer copy:

- S2 is passive: no battery, no chips, nothing to charge or power.
- The headset path is wired straight through. S2 doesn't process call audio.
- The recording output puts one voice on each channel. S2 can't mix them. If both
  voices are on both channels, something after S2 mixed them (a mono input, mono
  mode, or audio processing).
- What's plugged into the MIC jack is connected to the live call's microphone line.
  A mono plug or input, a combo port, noisy plug-in power or a ground loop can change
  how the caller hears the customer.
- The caller's recording level follows the phone's call volume.
- Nothing can detect "RECAP is plugged in". A still meter only means no audio is
  arriving.
- Recorders and USB adapters can swap left and right.

## Copy rules

1. **Never promise which channel is which.** Tell customers to check with a short
   test recording.
2. **No fault verdicts.** Don't write "defective", "incompatible, get a different
   one" or "the headset is the issue". Say what the test isolates and what to check
   next. Leave the warranty decision to support.
3. **No circuit details.** No component values, dB figures, net names, Tip/Ring
   wiring tables or "the schematic shows". Turn a fact into an action.
4. **No unsupported numbers or promises.** No "fixes 90%", no "all phones", no "lasts
   indefinitely". Don't claim a recorder works unless we recorded a call with it.
5. **Plug-in power:** S2 doesn't need it. Use Igor's approved wording (2026-12-10)
   verbatim: "RECAP S2 requires no batteries, charging, or separate power supply. For
   the recommended recording setup, use a stereo microphone input with plug-in power
   enabled, where available. Never connect RECAP to phantom power." Don't explain why,
   and don't tell customers to turn it off. Revisit only after the bench test.
6. **Use the tools as they are now.** The menu is `recapmycalls.com/audio/`. The
   Scanner is at `/audio/scanner/` and checks inputs. Mic Check is at `/audio/rec/`
   and shows per-channel levels with processing off, so levels read lower than in
   other apps.
7. **Plain words.** Write what a customer can do. Don't use hedging that only a
   lawyer can act on.
8. **Jack names:** the S2 case has no printed labels (Igor, 2026-12-10), so the
   manual's names are the only names customers see. Use them the same way on every
   page: the **phone plug** (into the phone or its adapter), the **headset jack**, and
   the **MIC jack** (to the recorder). Say which jack is which by position or with the
   labelled product photo, never by a printed label. CALL / HEADSET / RECORD are internal
   schematic names: don't use them in the manual.

9. **Internal notes stay unpublished.** MkDocs publishes every `.md` under `docs/`. Put internal notes outside `docs/`, or add them to `exclude_docs` in `mkdocs.yml`.

10. **Describe what RECAP does, not how it's built.** Call it a call recording adapter.
    Don't say "passive splitter" or describe parts in customer copy.
