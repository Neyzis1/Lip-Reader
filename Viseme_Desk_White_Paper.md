# Viseme Desk
## A local workspace for reviewing speech in video
Product white paper • December 2026 • Early Windows build v1.111

### The problem
When dialogue is hard to hear or audio is missing, a video can still show when someone moves their lips. That can help an editor find where an existing caption belongs. It does not settle what was said: different sounds can look alike, and the camera may not capture the mouth clearly. Viseme Desk makes that distinction visible while you work.

### What the app does today
Viseme Desk is a working desktop-style app, not just the interface shown in a video. Open a local clip, select a mouth to track, and inspect the source frame, a close-up and adjacent moments on the same timeline. Import an existing subtitle file or enter captions yourself, adjust the timing, and export an SRT or a silent review video. The Windows build runs locally without uploading your footage.

**Tracks the mouth. Helps you time captions. Does not determine what someone said.** The current build does not automatically transcribe silent footage.

### Who it’s for
**Video editors:** Retiming an approved transcript after cutting an interview, even with playback muted.
**Archive and documentary teams:** Marking visible stretches of speech for review without presenting a reconstruction as a transcript.
**Researchers and educators:** Reviewing consented clips and comparing what is visually observable with a reference transcript where one exists.

---

## A clip, a mouth track, and a caption file

### A first session
1. **Open a local clip.** Start with a short H.264 MP4 or WebM, ideally with one speaker whose mouth is visible. On 64-bit Windows, extract the package and open `Viseme Desk.exe`; no Python setup is needed.
2. **Select the speaker.** Pause on a clear frame, click the speaker’s mouth in Source View, then choose **Track mouth**. Scrub or step through the video and check that the box is still on the same person. Leave lost tracking unmarked.
3. **Review and time the text.** Import an SRT with known lines, or type your own. Use the close-ups to check the start, pauses and end of each cue. Caption text comes from the editor, not the mouth tracker.
4. **Export.** Save the SRT for your editor, or export a silent WebM of the review view. Preview the export before sharing it.

### What is measured
The tracker uses [MediaPipe Face Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker?tab=Web) to find face landmarks in sampled frames. Viseme Desk follows the selected mouth and shows changes in lip opening. This is a measurement of visible movement, not an audio waveform or a word prediction. The bundled Wembley example has two prepared tracks and illustrates caption review; it is not evidence that the tracker can automatically separate speakers.

**Figure 1. Wembley example.** The captions in the Michael Jackson and Princess Diana clip are an editorial reconstruction, not words recovered from the silent footage. The example shows how the workspace displays, reviews and times captions.

---

## What we’re building toward

### 01 / Make tracking easier to verify
Improve stability on head turns and partial occlusions. Make tracking gaps obvious and make it easier for the editor to reselect a mouth after a cut or a missed segment. Test speaker switching before promising it on arbitrary clips.

### 02 / Test suggestions, not automatic quotes
Evaluate a visual-only speech-recognition model, such as [Auto-AVSR](https://github.com/mpc001/auto_avsr), as a separate optional feature. Keep unedited suggestions distinct from human-edited or source-verified text. Leave uncertain segments blank rather than filling them with a plausible line. No speech-recognition engine is bundled in v1.111.

### 03 / Measure performance before shipping
Build a consented test set with known transcripts and keep its audio out of the visual-only run. Report word error rate (insertions, deletions and substitutions divided by the number of reference words), how much footage the model leaves unanswered, and how often the mouth track is lost. Break results out by angle, lighting and image quality. Compare raw predictions with reference text before making any accuracy claim; a polished showcase clip is not a benchmark.

### What responsible use looks like
Use footage you own or have permission to process. Label reconstructions when sharing them. Do not treat mouth motion or an unverified suggestion as proof of anyone’s words. Profiles, cuts, hands over the mouth and low-resolution footage can all defeat tracking; even a clear image can leave the words ambiguous.

**A useful first test:** Take a 10-second clip with a known transcript, mute it, retime the captions in Viseme Desk, then compare with the original sound to check where the cues land. That tests the workflow without mistaking caption timing for lip-reading accuracy.
