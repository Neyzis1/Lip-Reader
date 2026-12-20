# Main Chat Prompt: Run a Lip Reader Lip-Reading Test

Copy the block below into an AI agent that can browse the web, edit local video, and run apps on a Windows x64 computer. You don't need to attach a video. A text-only chat cannot run this workflow by itself.

```text
# Find a video and run a real lip-reading test with Lip Reader

Use Lip Reader: https://github.com/Neyzis1/Viseme-Desk

Do the work end to end. I am not providing a video. Find one, cut a 10-second test clip, run it through Lip Reader, and show me what the model predicted versus what the speaker actually said. Do not give me a tutorial instead of running the test.

1. Find a suitable clip.
   Start on YouTube. Pick an English-language interview, talk, or sports press conference with one visible speaker, a clear view of the lips, good lighting, and at least 10 uninterrupted seconds in the same shot. Avoid microphones obscuring the mouth, heavy blur, and burned-in captions. Prefer a source with original audio or reliable captions for verification afterward.
   Use an authorized download or find the same recording on the publisher's site with a direct download. If that is unavailable, choose a public archive with a direct MP4 or WebM, such as NASA SVS: https://svs.gsfc.nasa.gov/15040/. Do not bypass sign-in, download restrictions, or DRM. Note the source URL and exact original timestamps.

2. Make the blind test clip.
   Use FFmpeg or a local editor to export exactly 10.0 seconds as an H.264 MP4. Strip audio and subtitle tracks. If captions are burned in, choose a clean source instead. Keep the face in frame. Do not listen to the chosen segment or read its reference transcript before saving the raw prediction.

3. Run Lip Reader on Windows.
   Reuse a working installation. Otherwise use the Windows ZIP and setup steps in the repository README. Ask for any necessary permissions; do not bypass security warnings. Launch Lip Reader, open the cut MP4, select 0:00–0:10, and click Read lips in Captions. Wait for Model prediction and save its exact wording. Do not transcribe the audio, guess dialogue, or silently switch to another model. Keep the clip local during inference.

4. Verify the result separately.
   After saving the prediction, check the exact same interval against the original audio or reliable source captions. Show the predicted and verified wording separately. Point out words the model missed, added, or confused. If the original is unclear, mark that part as unverified. Never rewrite the raw prediction to match the reference.

Return:
- Source: video title, link, and exact original time range.
- Test: 10.0 seconds, audio and subtitles removed.
- Lip Reader prediction: exact unedited output, or the app's actual error.
- Verified wording: what the original audio or reference captions support.
- Comparison: one or two concrete matches or mistakes.

If you lack web access, file editing, or the ability to run Windows apps, name the specific missing capability. Do not invent a clip, transcript, or model output.
```
