# Lip Reader

> **New: Lip Reader v1.113 Beta.** Compare Auto-AVSR, MSP-VSR and MultiVSR on the same silent clip. [Download the beta for Windows](https://raw.githubusercontent.com/Neyzis1/Lip-Reader/main/Lip_Reader_v1.113_Compare_Beta_Windows.zip) · [Setup instructions](OPTIONAL_MODELS.md) · [AI comparison prompt](COMPARE_MODELS_PROMPT.md).
>
> The stable v1.112 download below is unchanged and runs Auto-AVSR only. The beta engines were tested together on Linux; the Windows package is experimental.

Lip Reader is a Windows app that uses [Auto-AVSR](https://github.com/mpc001/auto_avsr) to suggest English captions from visible lip movement. It does not listen to the audio or upload your footage.

[![Download Lip Reader for Windows](https://img.shields.io/badge/Download-Windows%20v1.112-1679C4)](https://raw.githubusercontent.com/Neyzis1/Lip-Reader/main/Lip_Reader_v1.112_Windows.zip)

> Lip Reader is the new name for Viseme Desk. The repository URL and [legacy Windows download](Viseme_Desk_v1.112_VSR_Windows.zip) remain unchanged.

## Start here: Windows x64

1. **[Download the Windows ZIP](https://raw.githubusercontent.com/Neyzis1/Lip-Reader/main/Lip_Reader_v1.112_Windows.zip)** and extract the entire folder. GitHub does not preview this archive. If you land on the file page, click the download arrow next to **Raw**.
2. Install **64-bit Python 3.12** with the Windows Python launcher if you do not already have it. Run `SETUP_WINDOWS.cmd` once. Setup needs an internet connection and downloads the official recognition model (about 1 GB). The ZIP does not include that checkpoint.
3. Run `START_WINDOWS.cmd` and keep its console window open. In the app, choose **Open video**, select **0.6–12 seconds** of clear speech, then click **Read lips** in **Captions**. If multiple faces are visible, click the intended speaker’s mouth on a frame within the selected range.

Review the result under **Model prediction**. To save it as subtitles, choose **Add to editor → Apply captions → Export SRT**. You do not need to mute the original file. Recognition runs locally after setup.

## Run a test with an AI agent

[**Main Chat Prompt: Run a Lip Reader Lip-Reading Test**](MAIN_CHAT_PROMPT.md). This is the stable Auto-AVSR prompt. For the three-model beta, use the [AI comparison prompt](COMPARE_MODELS_PROMPT.md).

## How it works

The app uses **visual speech recognition**: it predicts words from a sequence of mouth movements. It is not speech-to-text from audio, and it does not reconstruct the speaker’s voice.

```mermaid
flowchart LR
    A["Local video segment"] --> B["Detect and track the face"]
    B --> C["Align the mouth frames"]
    C --> D["Auto-AVSR: visual model"]
    D --> E["Review the prediction"]
    E --> F["Export SRT"]
```

| Stage | What Lip Reader does |
| --- | --- |
| **Read the frames** | It decodes the selected segment at 25 frames per second. Audio and existing subtitles are not passed to the model. |
| **Find the mouth** | MediaPipe estimates facial landmarks. The app aligns a 96 × 96 mouth crop for each frame and can stop if it loses the face or detects too little movement. |
| **Predict words** | The visual-only Auto-AVSR checkpoint reads the sequence of crops and returns its best English text. It runs locally after setup. |
| **Check and export** | The prediction stays separate from your captions until you add it to the editor. You can fix the text and segment timing before exporting an editable SRT. The app does not infer a separate timestamp for each word. |

## Check it with a clip you know

1. Choose a 3–8 second clip with known words, a clear view of one speaker and no camera cut.
2. Run **Read lips**. You can keep the audio track in your file; the app ignores it. Keep the unedited prediction for the comparison.
3. Listen to the same segment or compare it against reliable captions. Count words the model replaced, missed, or added. Count punctuation and capitalization separately if they matter to you.

**Example test:** On [Julian Treasure’s TED talk](https://www.youtube.com/watch?v=eIho2S0ZahI&t=18s), we ran a 5.36-second, 1080p excerpt with no audio or subtitle tracks. The unedited prediction matched **23 of 23 words** in the [official TED captions](https://www.ted.com/talks/julian_treasure_how_to_speak_so_that_people_want_to_listen?view=transcript), ignoring punctuation and case. A separate clip with the speaker partially obscured by a microphone produced incorrect words. This is a spot check, not an accuracy claim; we did not verify whether the TED talk appears in the model’s training data.

## Under the hood & further reading

| Component | Role |
| --- | --- |
| **Lip Reader** | The local Windows workspace, mouth preview, clip selection, caption editor and SRT export. |
| **[Auto-AVSR by Ma et al.](https://doi.org/10.1109/ICASSP49357.2023.10096889)** | The research behind the visual speech model. The setup downloads the `vsr_trlrs2lrs3vox2avsp_base.pth` checkpoint separately; the archive includes attribution and licenses for bundled code. |
| **[MediaPipe Face Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker)** | Face landmarks used to follow and align the mouth. Landmarks alone do not tell you which words were spoken. |

For a closer look: [Auto-AVSR mouth-cropping notebook](https://github.com/mpc001/auto_avsr/blob/main/tutorials/mouth_cropping.ipynb) · [Inference notebook](https://github.com/mpc001/auto_avsr/blob/main/tutorials/inference.ipynb) · [Upstream model zoo](https://github.com/mpc001/auto_avsr#model-zoo).

## What’s in the ZIP?

- The app and its source: `desk.py`, `worker.py`, `web/`, and `engine/`.
- **`START-HERE.md`** with setup, troubleshooting, and credits.
- Windows setup and launch scripts.

**Accuracy:** Start with one front-facing speaker in good lighting. The app produces a prediction for the selected segment, not a verified transcript or word-by-word timestamps. Review it against source audio before quoting someone.

[Product white paper](Lip_Reader_White_Paper.md) · [Reusable video and panel prompt](CHATGPT_VIDEO_PROMPT.md)

<details>
<summary>Verify the download (optional)</summary>

In PowerShell, from the folder where you saved the ZIP:

```powershell
Get-FileHash .\Lip_Reader_v1.112_Windows.zip -Algorithm SHA256
```

Expected SHA-256: `193C0ABE63AB83F7CA963775EFB688E187818A3A1C4C24881A5009896B12BAE4`

</details>


