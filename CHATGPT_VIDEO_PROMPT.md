# Lip Reader: reusable panel and video prompt

**Quick start:** Paste the prompt below into ChatGPT with your new source clip. For the closest visual match, also attach a screenshot or short export of the approved Lip Reader Captions Panel. Add an SRT or timestamped transcript if you have one. The example uses the desktop layout; change the canvas only if you need another format.

## Copy-and-paste prompt

Create a Lip Reader v1.112 interface mockup and render a finished video of that interface playing my attached source clip. Match the approved Lip Reader Captions Panel reference if attached. Treat the new footage as footage to composite, not as a scene to regenerate. Keep the people, expressions, and framing intact.

### Panel and layout

- Use a dark matte desktop app with a compact Lip Reader v1.112 header, understated separators, and small consistent outline icons for opening a video, settings, and export. Keep the main player large on the left and the original **Captions** panel on the right. Do not duplicate the captions panel or add unrelated dashboards.
- In the Captions panel, show speaker, timestamp, and text; softly highlight the active cue. Put a restrained transport bar and progress scrubber below the player. Keep colors subdued: charcoal surfaces, off-white text, green for speaker A, lilac for speaker B. Do not add a ScriptCaption badge.
- Add thin corner brackets around each visible target mouth, using its speaker color. Track each mouth independently, smooth jitter without lag, and hide a bracket when its mouth is obscured or offscreen. Do not draw a white facial mesh over the footage.
- When the reference includes the three small mouth views, preserve that row: show previous, current, and next frames from the active speaker's mouth region, with the current view emphasized. Keep those crops secondary to the main player. Do not imply usable tracking if a mouth is hidden.

### Footage and captions

- Work from the supplied video. If I haven't specified a range, select a coherent 10–15-second section with clearly visible speech, or use the full clip if shorter. Preserve natural motion and framing. Use the original timing at normal speed unless I ask for a slow-motion insert. Keep the export silent by default.
- Use supplied or source-audio-verified text and align it to each visible speaker. Start when that speaker starts, end when they stop, and clear the main subtitle during pauses. Keep text readable by shortening display chunks rather than leaving them on screen during silence. If word-level timing is available, highlight only the spoken word, without revealing future words early.
- Keep distinct provenance: use "Reconstruction" for reconstructed lines; use "Unresolved" when a silent or obscured speaker cannot be transcribed reliably. If a visual-only speech model is actually run, label its unedited output "Model prediction," not a verified transcript. Never fill gaps with invented speech or show fabricated confidence scores.

### Render and verify

1. Produce a still of the panel and a finished silent MP4; keep the desktop reference canvas at 1440 × 838 unless I request another size. Use H.264 and the source frame rate when practical. Keep overlays and labels crisp by rendering them as actual UI, not generating them inside a video model.
2. If you have the ability to render, use a repeatable workflow (for example HTML/CSS and Canvas for the interface, frame-based mouth tracking, and FFmpeg for encoding). Also return the caption track as SRT or JSON. If rendering isn't available, return runnable files or code and state what remains unrendered.
3. Review the beginning, speaker changes, pauses, and ending. Confirm that brackets stay on the correct mouths, captions don't appear before speaking begins, the player remains the main focus, no subtitle is clipped, and the final file has no audio track. Report any uncertain cues without guessing.
