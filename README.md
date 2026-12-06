# Sketch to Pose

Turn a drawing or photo of a person into a 3D pose on a cel-shaded body, for drawing reference.

- **Detect pose**: finds the body and hand joints in a picture (MediaPipe).
- **Match 3D body**: reads a photo in 3D — pose with depth, all ten fingers, height, build and skin colour (InstantHMR).
- **Guided match**: pick the closest of a few renders, question by question.
- Pose the body directly by dragging joints, shape it with every MakeHuman slider, choose skin tone, shading and hair.
- Export for PoseMy.Art (.pmap) or ControlNet (OpenPose JSON and image), or save the picture.
- **Clock**: a silly side-view clock mode.

Everything runs in the browser; nothing is uploaded anywhere.

## Files

```
index.html                         the whole app
models/
  pose_landmarker_full.task        MediaPipe body model
  hand_landmarker.task             MediaPipe hand model
  vision_wasm_internal.wasm        MediaPipe engine (tasks-vision 0.10.14)
  instanthmr-small.onnx.gz.part0   InstantHMR small network, split in two parts
  instanthmr-small.onnx.gz.part1     (each under GitHub's 25 MB upload limit)
  mhr-body.onnx                    MHR body graph used with InstantHMR
  LICENSE-SAM.txt                  licence for the InstantHMR weights
```

The page loads the model files from `models/` the first time you use Detect pose or Match 3D body. The InstantHMR network's weights are rounded to 8 significant bits and gzipped to halve the download; the results are the same to within a few millimetres.

## Publish with GitHub Pages

1. Create a repository and upload everything in this folder, keeping the `models` folder. The web uploader works, because every file is under 25 MB.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute the app is live at `https://<your-username>.github.io/<repository-name>/`.

The page also loads three.js, the MediaPipe script and ONNX Runtime Web from the jsDelivr CDN, so it needs an internet connection. Opening `index.html` straight from your computer won't load the models (browsers block that); use GitHub Pages or any local web server, such as `python -m http.server`.

## Licences and credits

- App code: MIT (see `LICENSE`).
- Body: [MakeHuman](http://www.makehumancommunity.org/) base mesh, targets and skeleton — CC0.
- Skin tones 1–10: built on the [Monk Skin Tone Scale](https://skintone.google/) by Google — CC BY 4.0.
- [MediaPipe](https://ai.google.dev/edge/mediapipe) pose and hand models and engine — Apache 2.0, Google.
- [InstantHMR](https://github.com/mohamdev/InstantHMR) network weights and `mhr-body.onnx` — **SAM License** (Meta), full text in `models/LICENSE-SAM.txt`. The small network is for **non-commercial use only**, and the licence forbids military, weapons, nuclear and espionage uses. The MHR body model itself is Apache 2.0 (Meta).
- [three.js](https://threejs.org/) r150 and [ONNX Runtime Web](https://onnxruntime.ai/) — MIT.
- Hair is generated procedurally from the body's scalp.
