# Viseme Desk

Viseme Desk is a Windows app that uses [Auto-AVSR](https://github.com/mpc001/auto_avsr) to suggest English captions from visible lip movement. It does not listen to the audio or upload your footage.

[![Download Viseme Desk for Windows](https://img.shields.io/badge/Download-Windows%20v1.112-1679C4)](https://raw.githubusercontent.com/Neyzis1/Viseme-Desk/main/Viseme_Desk_v1.112_VSR_Windows.zip)

## Start here: Windows x64

1. **[Download the Windows ZIP](https://raw.githubusercontent.com/Neyzis1/Viseme-Desk/main/Viseme_Desk_v1.112_VSR_Windows.zip)** and extract the entire folder. GitHub does not preview this archive. If you land on the file page, click the download arrow next to **Raw**.
2. Install **64-bit Python 3.12** with the Windows Python launcher if you do not already have it. Run `SETUP_WINDOWS.cmd` once. Setup needs an internet connection and downloads the official recognition model (about 1 GB). The ZIP does not include that checkpoint.
3. Run `START_WINDOWS.cmd` and keep its console window open. In the app, choose **Open video**, select **0.6–12 seconds** of clear speech, then click **Read lips** in **Captions**. If multiple faces are visible, click the intended speaker’s mouth on a frame within the selected range.

Review the result under **Model prediction**. To save it as subtitles, choose **Add to editor → Apply captions → Export SRT**. You do not need to mute the original file. Recognition runs locally after setup.

## What’s in the ZIP?

- The app and its source: `desk.py`, `worker.py`, `web/`, and `engine/`.
- **`START-HERE.md`** with setup, troubleshooting, and credits.
- Windows setup and launch scripts.

**Accuracy:** Start with one front-facing speaker in good lighting. The app produces a prediction for the selected segment, not a verified transcript or word-by-word timestamps. Review it against source audio before quoting someone.

[Product white paper](Viseme_Desk_White_Paper.md) · [Reusable video and panel prompt](CHATGPT_VIDEO_PROMPT.md)

<details>
<summary>Verify the download (optional)</summary>

In PowerShell, from the folder where you saved the ZIP:

```powershell
Get-FileHash .\Viseme_Desk_v1.112_VSR_Windows.zip -Algorithm SHA256
```

Expected SHA-256: `9BDE2A452E550E1C2128571A7CF6C304AC9E054FF968E6DD135BC52110110794`

</details>
