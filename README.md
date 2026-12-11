# JENCAMCHECK

A browser-based face-pose and sound-level demo. Video analysis happens in the browser; the app does not upload camera footage. Alert clips are recorded locally and can include microphone audio.

## Run locally

From this directory, start a local web server:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a modern browser. Allow camera and microphone access when prompted, or choose a local video file. The MediaPipe library, WASM runtime, and face model load from public CDNs, so an internet connection is required.

Camera/microphone access generally requires HTTPS or `localhost`; opening `index.html` directly as a `file://` URL may not work. To stop the server, press Ctrl+C in the terminal.
