# flote 4.5

- Local search now uses the ONNX Runtime bundled with the source, so building flote no longer requires the retired Swift package repository.
- Updated the engines for local dictation, meeting transcription and on-device chat. The meeting helper retains its Metal memory limit and word timestamps.
- Updated Sparkle and the tokenizer used by multilingual search.

Build 29 supports macOS 14 and later on Apple Silicon and Intel. The public package uses ad-hoc signing and Sparkle verifies the signed updater feed and download. macOS may ask you to approve the first launch or renew app permissions.
