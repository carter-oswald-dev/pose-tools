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
  face_landmarker.task             MediaPipe face model, for face expressions (download it, see below)
  vision_wasm_internal.wasm        MediaPipe engine (tasks-vision 0.10.14)
  instanthmr-small.onnx.gz.part0   InstantHMR small network, split in two parts
  instanthmr-small.onnx.gz.part1     (each under GitHub's 25 MB upload limit)
  mhr-body.onnx                    MHR body graph used with InstantHMR
  LICENSE-SAM.txt                  licence for the InstantHMR weights
  hair/*.json, hair/*.png          detailed hair meshes (✦ styles) and their cut-out masks, converted from MakeHuman proxies;
                                   the hair list has a Men's / Women's filter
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
- Face expression: **Detect face** (and Detect pose) reads the face in the photo with MediaPipe's face landmarker (smile, frown, open mouth, pucker, raised or lowered brows, wide, squinting or closed eyes, gaze) and puts it on the 3D body using MakeHuman's face pose units (CC0). It works on drawings, comics, paintings, statues and game renders too: it looks at the whole picture, close crops around the head (from the body dots) and windows across the picture, each as-is, with more contrast and as softened greyscale (which helps line art, painted textures and unusual skin colours like blue or marble). Every face it finds is checked again close up, so faces "seen" in rocks or splatter are thrown out, and the steadiest, biggest face wins. Cartoon faces (big eyes, simplified features) can still defeat it; place the points by hand then. After detecting, a separate **Face points** box opens under the drawing (or tick **Edit face**): a close-up of the face with 22 points on the brows, eyes and mouth. Drag any that landed slightly off and the 3D face follows; the body dots stay in the main editor. It also works without detection, starting from a neutral face on the body's eye dots. The Face expression sliders in the 3D panel fine-tune it, and Neutral resets it.
  The face model isn't in this repo: download `face_landmarker.task` from Google (https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task, Apache 2.0) and put it in `models/`. Without it the sliders still work.
- Shading: two-tone, two-tone with highlight, all 9 ramp steps, or smooth with many shades (easiest for tracing faces and hands: skin and hair in greyscale, the suit in shades of its own colour).
- Clothed by default: every body wears the same outfit, a skin-tight navy suit (neck to wrists and ankles) with yellow panel lines at the neck base, armholes, elbows, waist, leg openings, knees, wrists and ankles. It's painted onto the body so it fits every shape and pose. The Clothed button (also in full screen) turns it off for the bare body.
- Lines: on/off (side panel and full screen) hides all the dark ink: the outline round the body, hair and eyelids, the hair strand lines and the contours. Useful with the smooth grey shading when the lines hide detail. The suit's yellow panel lines stay.
- Eyes have an iris and pupil. Pick the colour from the Eyes menu: dark brown, brown, hazel, amber, green, blue or grey. They follow the shading mode: two flat tones, nine steps, or smooth grey (lighter eyes stay a lighter grey). Random person picks a likely eye colour for the skin tone.
- Save image renders a PNG at the size you pick (up to about 16 million pixels in Safari). Nothing downloads on its own: a box offers Download, As .zip, or Open image (on iPhone or iPad, open it and press and hold to save to Photos). Exports work the same way.
- Hair: the plain styles are generated from the body's scalp. The ✦ styles are converted from the MakeHuman community [Hair 01 asset pack](http://www.makehumancommunity.org/), listed there as CC0. Authors: MargaretToigo (the six bobs), Cortu Johnstone (long with straight bangs; curly bob, from "Strawberry Cloud", shortened to chin length), culturalibre (short side part; short textured, after an original by swift502), littleright (bob cut), o4saken with edits by punkduck (long, side-swept), Elvaerwyn (the three braids, after MakeHuman Braid 01; Spiky quiff, from the [Hair 02 pack](https://static.makehumancommunity.org/assets/assetpacks/hair02.html), CC-BY) and RehmanPolanski (bun, after MakeHuman Ponytail 01). The men's short crop, classic short, short taper, side-swept fringe, long straight and low ponytail are MakeHuman's own hair from the [system assets](https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html) (CC0); some were re-fitted to the body from MakeHuman's base mesh (CC0). Thank you all.
