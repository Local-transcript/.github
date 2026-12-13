# Local Transcript

Privacy-first meeting recorder and transcriber that runs on your own computer.
Your recordings and transcripts stay on the device.

The project follows a core + clients design:

| Repository | What it is |
|---|---|
| [core](https://github.com/Local-transcript/core) | `local-transcript-core`: the background service (`ltcd`) and the `ltc` command line. It does all the work (recording, storage, transcription) with or without a window. |
| ui *(coming)* | The desktop app. It only displays things, and the whole interface is built from files you or your coding agent can change while it runs. |
| themes *(coming)* | Shareable themes (look + layout), and later a theme registry. |

The previous single-repo app is [GrzeskoByte/local-transcript](https://github.com/GrzeskoByte/local-transcript).
