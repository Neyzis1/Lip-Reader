# Compare models (beta)

Lip Reader still defaults to Auto-AVSR. The optional Compare models mode runs Auto-AVSR, MSP-VSR and MultiVSR sequentially against the **same selected speaker and segment**. Each model gets its own required visual input. The video, any temporary crops and the predictions stay on the computer. The models do not receive audio or captions.

[Download Lip Reader v1.113 Beta for Windows](https://raw.githubusercontent.com/Neyzis1/Lip-Reader/main/Lip_Reader_v1.113_Compare_Beta_Windows.zip). The Windows package is experimental; all three engines were tested together on Linux.

## Set up on Windows x64

1. Extract this beta to a **new folder**, separate from your existing Lip Reader. Install 64-bit Python 3.12 if needed. Run `SETUP_WINDOWS.cmd` from the beta to prepare Auto-AVSR. If you already have the exact checkpoint, see `START-HERE.md` for installing it from a local file instead of downloading it again.
2. Install [Git for Windows](https://git-scm.com/download/win) and make sure `git --version` works in your terminal if you want to use MultiVSR.
3. Open PowerShell in the extracted `Lip_Reader` folder. Choose which optional models to install. The commands require internet access and do not need administrator rights.

   ```powershell
   py -3.12 setup_optional.py both
   # Or install only one:
   py -3.12 setup_optional.py msp
   py -3.12 setup_optional.py multi
   ```

   Use only the model code and sources linked below. The installer uses a pinned revision and verifies the downloaded files. The MultiVSR upstream code is cloned to your machine, not included in this archive. Review upstream terms before redistributing any of its code or weights. Do not ignore antivirus warnings. A partial installation leaves the standard Auto-AVSR mode available.

4. Start `START_WINDOWS.cmd`, open a video, choose a clear 0.6–12 s segment and select **Compare models (beta)** under Captions. Click the intended mouth if the frame has multiple faces. Click **Read lips**. Short clips are best for the first run.

The two optional engines download about 5.8 GB of model weights combined, in addition to Auto-AVSR and the Python environments. Keep at least 12 GB free. The optional engines use CPU in this beta; several minutes may be necessary on some computers. Failed or missing backends are shown separately.

## Read the results

- Each model's output is shown unedited. **Shared wording** finds literal two-or-more-word matches ignoring case and punctuation. It is not a confidence score, proof of agreement on timing, or a verified transcript.
- To edit or export captions, explicitly select a successful model prediction and click **Add to editor**. The app does not combine sentences or autofill missing words.
- Compare raw predictions against known speech before relying on them. Do not attribute an unverified prediction to a real person as a quote.

Upstream: [Auto-AVSR](https://github.com/mpc001/auto_avsr) · [MSP-VSR](https://huggingface.co/MahmoodAnaam/MSP-VSR) · [MultiVSR](https://github.com/Sindhu-Hegde/multivsr).

