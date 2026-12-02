# Return Window reader models

Enhanced OCR reads mixed Arabic and English on receipt photos and event flyers. In Return Window for Android, open **Settings → Enhanced Arabic–English reader** to download the weights. Recognition runs on the phone after installation.

The v1 download is 90.4 MB and expands to 106.9 MB. It contains photo and printed-text recognizers, a word verifier, Arabic word frequencies, and Arabic and English Tesseract data. The Android app supplies the compact recognizers and native runtime.

[Download the v1 weights and file checksums](https://github.com/rsm23/return-window-reader-models/releases/tag/v1)

The archive SHA-256 is `527db516ee57f994f2c98ca630253f703ecb827bbad2db1928a207ae2b7bef9b`. The app verifies the archive and each extracted file against the manifest in its signed APK.

The component sources and licenses are listed in `NOTICE`, `LICENSE.upstream`, and `WORDFREQ-NOTICE.md` inside the ZIP. The Arabic frequency list is distributed under CC BY-SA 4.0.
