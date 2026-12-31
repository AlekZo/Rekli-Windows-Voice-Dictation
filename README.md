# Rekli · Offline voice dictation for Windows

Press a hotkey, speak, and Rekli types into the Windows app you were using. Speech recognition runs on your CPU after a one-time model download.

[Download Rekli.exe](https://github.com/AlekZo/Rekli-Windows-Voice-Dictation/releases/latest/download/Rekli.exe) · [Release notes](https://github.com/AlekZo/Rekli-Windows-Voice-Dictation/releases) · [Русский](README.ru.md)

## Quick start

1. Download and run **Rekli.exe** on a Windows 10 or 11 x64 PC.
2. In the setup wizard, choose your interface language. On the speech page, select a model and recognition language, then click **Download model**. Test your microphone and save your settings.
3. Focus the text field where you want to dictate. Press **Ctrl+Alt+Space**, speak, then press it again or click **Stop & Insert**.

Open the tray menu to change the shortcut, reopen the setup wizard, or recover recognized text if the target app blocks insertion.

## Speech models

Rekli v1.4.0 offers three local models.

| Model | When to choose it |
| --- | --- |
| [TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) | Compact downloads. Choose a language and Rekli installs the corresponding official pack (roughly 30–38 MiB). The upstream catalog covers 75 languages and script variants. |
| [GigaAM Multilingual v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2) | Multilingual dictation with punctuation and capitalization. The model supports 21 languages, including Russian and English. Rekli uses the CPU ONNX export. |
| [Parakeet TDT v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | The default choice for multilingual dictation with automatic language selection. NVIDIA lists 25 languages, including English and Russian. |

In **Settings → Speech**, choose **1. Speech model** first, then choose **2. Recognition language**. TinyASR downloads the pack for the selected language. GigaAM offers 21 language codes, and Parakeet detects the language automatically. Punctuation and capitalization depend on the model and recording.

## Project at a glance

| Area | What Rekli does |
| --- | --- |
| Dictation | Records from the selected microphone, shows live input levels, and inserts text into the original app. |
| Recording controls | Offers a compact overlay, optional progressive typing, and removal of standalone English filler words. |
| Windows integration | Runs in the system tray and can start with Windows. If insertion fails, the tray can recover the transcript. |
| Privacy | Processes speech on the PC, holds audio in memory, and stores local preferences under `%APPDATA%\GrokVoice\`. Optional NanoKVM output sends recognized text to the configured device. |
| Engineering | Python and PySide6 desktop app, CPU inference, Windows text insertion, and a single-file executable with checksum-verified updates. |

## Updates

Use **Check for updates…** from the tray. Rekli verifies the executable's SHA-256 checksum before installing an update with your confirmation. If you still use v1.3.10 or earlier, download the latest executable manually, quit Rekli, and replace the old copy.

## Verify the download

Download `Rekli.exe` and `SHA256SUMS.txt` from the same GitHub release. In PowerShell, run:

```powershell
Get-FileHash .\Rekli.exe -Algorithm SHA256
```

Compare the result with the value next to `Rekli.exe` in `SHA256SUMS.txt`. A match verifies that your file matches the release. You can also scan the downloaded file with Windows Security or your usual antivirus. The release's `Rekli.build.json` records the build details, Authenticode status, and Microsoft Defender scan result when available.

## Troubleshooting

- **No microphone signal?** Select the device and use **Test microphone** under **Settings → Microphone**. Check Windows desktop microphone permissions and mute controls.
- **Model missing?** Install it under **Settings → Speech** while online.
- **Text didn’t appear?** Use **Copy undelivered text** in the tray. Some elevated applications and protected fields block simulated input.

## More projects

| Project | Focus |
| --- | --- |
| [Video Grabber](https://github.com/AlekZo/video-grabber) | Browser extension for saving video from web pages. |
| [PDF OCR](https://github.com/AlekZo/pdf-ocr) | Converts scanned PDFs into Markdown and searchable PDFs. |

## License and support

Dependencies and models keep their own licenses.

[Report an issue](https://github.com/AlekZo/Rekli-Windows-Voice-Dictation/issues) · [Support development](https://boosty.to/donate_zotov/donate)
