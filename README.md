# Threshold for the web

Threshold's scenes drawn in the browser.

- `engine/`: the engine written for WebGPU, with the Mac app's controls. Its page is `experiments/webgpu.html`.
- `vr/`: the viewer and its engines (WebGL 2, fragments, WebGPU), also in VR. The WebGPU engine uses its scene reader, its look and its shader translator.
- `tools/`: the shader translator's source (`glsl-to-wgsl`), the browser check, and `copy_engine_metal.py`, which takes the Metal text from a checkout of [Threshold-engine](https://github.com/Halopend/Threshold-engine).

Scenes, effects and the engine's text are read from GitHub when a page opens, so none are kept here. They come from [the app's repository](https://github.com/Halopend/MetalRaymarch-main).

To try it: `python3 -m http.server`, then open `http://localhost:8000/experiments/webgpu.html`.
