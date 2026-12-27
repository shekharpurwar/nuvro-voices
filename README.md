# Nuvro voices

Recorded voices that read the pages of the Nuvro app aloud. They are not part of the app, so the app stays small: each person adds only the voice they want.

## Voices

| File | Voice | Size |
|---|---|---|
| [alpha.voice](https://github.com/shekharpurwar/nuvro-voices/raw/main/alpha.voice) | Woman, Hindi | 73 MB |
| [emma.voice](https://github.com/shekharpurwar/nuvro-voices/raw/main/emma.voice) | Woman, British | 60 MB |
| [george.voice](https://github.com/shekharpurwar/nuvro-voices/raw/main/george.voice) | Man, British | 71 MB |
| [heart.voice](https://github.com/shekharpurwar/nuvro-voices/raw/main/heart.voice) | Woman, American | 61 MB |
| [michael.voice](https://github.com/shekharpurwar/nuvro-voices/raw/main/michael.voice) | Man, American | 68 MB |
| [omega.voice](https://github.com/shekharpurwar/nuvro-voices/raw/main/omega.voice) | Man, Hindi | 74 MB |

All voices are here.

## Add a voice to the app

In Nuvro tap your name at the top, then **Voices**, then **Download** beside the voice you want. It is loaded once and then works without internet.

If the download does not work on your device, use the file:

1. Tap a file in the table above. It is saved in your downloads.
2. In Nuvro tap your name at the top, then **Voices**, then **With a link and a file instead**, then **Add a voice file**.
3. Choose the file. The voice is ready at once.

A voice can be removed again in the same place. It is not part of the app's backup.

## About the voices

The voices are computer voices, not real people. They were made with [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad (Apache 2.0).

## The files

A file has the letters `NVOICE1` and a line break, the length of the list (4 bytes), a list as JSON, and the sounds (Opus in WebM). `index.json` holds the size and the SHA-256 of each file; the app checks both.

This repository holds only voices. Never add personal data, app code or keys.
