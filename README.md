# Nuvro voices

Recorded voices that read the pages of the Nuvro app aloud. They are not part of the app, so the app stays small: each person adds only the voice they want.

## Voices

| File | Voice | Size |
|---|---|---|
| [alpha.voice](https://github.com/shekharpurwar/nuvro-voices/raw/main/alpha.voice) | Woman, Hindi | 73 MB |
| [heart.voice](https://github.com/shekharpurwar/nuvro-voices/raw/main/heart.voice) | Woman, American | 61 MB |
| [omega.voice](https://github.com/shekharpurwar/nuvro-voices/raw/main/omega.voice) | Man, Hindi | 74 MB |

Still to come: Woman, British; Man, American; Man, British.

## Add a voice to the app

1. Open this page in the browser of your phone or computer and sign in to GitHub.
2. Tap a file in the table. It is saved in your downloads.
3. In Nuvro tap your name at the top, then **Voices**, then **With a link and a file instead**, then **Add a voice file**.
4. Choose the file. The voice is ready at once and works without internet.

The **Download** button in the app does all this in one step. It works only when this repository is public. While it is private, use the steps above.

A voice can be removed again in the same place. It is not part of the app's backup.

## About the voices

The voices are computer voices, not real people. They were made with [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad (Apache 2.0).

## The files

A file has the letters `NVOICE1` and a line break, the length of the list (4 bytes), a list as JSON, and the sounds (Opus in WebM). `index.json` holds the size and the SHA-256 of each file; the app checks both.

This repository holds only voices. Never add personal data, app code or keys.
