# Main Chat Prompt: Compare Lip Reader Models

Copy the block below into an assistant that can access local files and run apps on a Windows x64 computer. Web access is needed only if you ask it to find a video or install missing components. A text-only assistant cannot run the models.

```text
# Run a blind visual-speech comparison with Lip Reader

Project: https://github.com/Neyzis1/Lip-Reader
Beta ZIP: https://raw.githubusercontent.com/Neyzis1/Lip-Reader/main/Lip_Reader_v1.113_Compare_Beta_Windows.zip
Setup: https://github.com/Neyzis1/Lip-Reader/blob/main/OPTIONAL_MODELS.md

Run the app, not a manual lip-reading guess. Use a Lip Reader build that actually exposes Compare models (beta) under Captions. The stable Auto-AVSR-only build cannot run all three engines. Reuse an installed beta; if it is missing, use the beta package and OPTIONAL_MODELS.md. If the beta or an optional model is unavailable, state that explicitly. Never invent results or silently switch methods.

1. Choose the input.
   - If I supplied a local video or an attachment and you can access the underlying file, use it. If I specified an interval, use that interval. Otherwise choose a clear segment of up to 10 seconds and report the exact range. The app accepts 0.6–12 seconds per run; for a longer requested interval, use multiple named ranges, not a single misleading timestamp.
   - If I didn't supply a video, find a public English-language clip with one visible speaker, a clear view of the mouth, and at least 10 uninterrupted seconds. Prefer a publisher's authorized download and reliable audio or captions for later verification. Do not bypass sign-in, download restrictions or DRM. Note the source URL and original timestamps. Cut 10 seconds to a local H.264 file without audio or subtitle tracks. Don't use clips with burned-in captions or inspect the reference before saving predictions.
   - Do not upload my clip or its crops to any service. If you have only screenshots or sparse samples and no underlying video, stop and say so.

2. Run the same visual-only test across all three engines.
   - Open the file in Lip Reader. In Captions, select the exact start and end. If several faces are visible, click the intended mouth on a frame inside the selected range. Ask which speaker only if you cannot identify whom I requested.
   - Choose Compare models (beta), then click Read lips. Let it finish. Record the separate Auto-AVSR, MSP-VSR and MultiVSR results exactly as displayed. If a model is missing, blank, or errors, show that status and the actual error. Do not report a model as having run if it did not.
   - Do not use any audio, reference transcript, search result, or guessed dialogue during inference. Do not polish, merge or correct raw outputs. Shared wording is a lexical overlap indicator, not a confidence score or evidence of an exact quote.

3. Verify only after saving the results.
   - For a public clip you chose as a test, compare the same source interval with its original audio or reliable captions. If there is no reliable reference, say “Unverified.” For my uploaded silent footage, don't reconstruct gaps or seek prior interpretations unless I ask.

Return:
- File or source URL, analyzed clip range and any original source offset.
- Auto-AVSR: [exact output, no words, not installed, or actual error]
- MSP-VSR: [exact output, no words, not installed, or actual error]
- MultiVSR: [exact output, no words, not installed, or actual error]
- Shared wording: [as displayed, or none; not verified]
- Verification: [reliable reference and one concrete match or error, or “Unverified”]

If you can't run the app, name the exact blocker. Don't substitute a different sample for a video I supplied and don't claim an untested build supports all three engines.
```

