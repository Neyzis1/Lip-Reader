# Lip Reader

Lip Reader (formerly Viseme Desk) is a Windows workspace for generating English visual-speech predictions from a short local video segment. It does not listen to the audio or upload your footage.

## Method

The app decodes video frames at 25 FPS, uses MediaPipe to locate the selected face, aligns a 96 × 96 mouth crop, and runs an English visual-only Auto-AVSR checkpoint. The raw prediction appears separately from the editable captions. You can apply the text and segment timing, then export SRT or a silent review video.

## Setup and evaluation

Use [the current Windows build and setup instructions](README.md#start-here-windows-x64). This build uses 64-bit Python 3.12 and downloads the model checkpoint during setup. Test on a 0.6–12 second segment with a well-lit, visible mouth. Compare the output against independently known words before using it as a quote.

## Limitations

Similar-looking mouth movements can produce different words. Blur, occlusion, a side angle, and camera cuts can degrade the prediction. The app does not infer a verified transcript, per-word timing, or the identity of a speaker. For testing, use public footage or clips you have permission to process.

## Credits and history

Recognition uses [Auto-AVSR](https://github.com/mpc001/auto_avsr) and [MediaPipe](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker). The Windows archive includes upstream notices. The [original Viseme Desk white paper](Viseme_Desk_White_Paper.pdf) describes the earlier caption-review build; use the current README for setup.
