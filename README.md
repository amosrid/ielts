# IELTS GO

An interactive browser-based IELTS practice app with tools for speaking, vocabulary, and study planning.

**Live demo:** [ieltsgo.vercel.app](https://ieltsgo.vercel.app)

## Highlights

- Speaking practice with audio recording, waveform visualization, and browser speech APIs.
- Vocabulary practice and study utilities.
- Browser-based interface built with HTML, CSS, and JavaScript.
- Local progress state and optional cloud-sync setup documentation.

Some browser features require microphone permission. Optional AI and cloud-sync features depend on their provider configuration; see [the cloud-sync setup guide](CLOUD_SYNC_SETUP_GUIDE.md).

## Run locally

Clone the repository and open `index.html` in a modern browser. No package installation is required for the static interface. Allow microphone access to use the speaking recorder.

## Project docs

- [Cloud sync setup](CLOUD_SYNC_SETUP_GUIDE.md)
- [Speaking restructure test notes](docs/testing/speaking-restructure.tdd.md)
- [Speaking restructure test](tests/speaking-restructure.test.js)
