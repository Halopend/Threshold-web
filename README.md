# Threshold for the web

Threshold's scenes drawn in the browser.

- `engine/`: the engine written for WebGPU, with the Mac app's controls. Its page is `experiments/webgpu.html`.
- `vr/`: the viewer and its engines (WebGL 2, fragments, WebGPU), also in VR. The WebGPU engine uses its scene reader, its look and its shader translator.
- `tools/`: the shader translator's source (`glsl-to-wgsl`), the browser check, and `copy_engine_metal.py`, which takes the Metal text from a checkout of [Threshold-engine](https://github.com/Halopend/Threshold-engine).

Scenes, effects and the engine's text are read from GitHub when a page opens, so none are kept here. They come from [the app's repository](https://github.com/Halopend/MetalRaymarch-main).

The website, https://halopend.github.io/MetalRaymarch-main/, takes `engine/`, `vr/` and the WebGPU page from here. The app's repository holds its other pages and names
the commit to use (`WebExport/web`), so a change here shows on the site once that is moved. Links to the front page and to the other experiments work only there.

To try it: `python3 -m http.server`, then open `http://localhost:8000/experiments/webgpu.html`.

## The scene reader, in the browser and in VR

`vr/` shows every scene in `Threshold/Examples`, without an export. The page asks GitHub
what is in that folder on `main`, so a scene is there once it is pushed. It reads the scene file and
the `.threshfx` files the scene uses, turns their Metal into GLSL in the page, and draws with WebGL 2.
It does not use three.js, and no code names a scene.

- `repo.js`: finds the files. `?ref=BRANCH` reads another branch, tag or commit
- `scene-file.js`, `effect-file.js`: read a scene and an effect, as the verified engine does
- `metal.js`: translates Metal to GLSL
- `shader.js`: writes a scene's shaders, after the engine's `Compiler.swift` and `ShaderLibrary.swift`
- `still.js`: one picture of a scene, for the gallery
- `renderer.js`: the passes. `page.js`, `xr.js`, `xr-panel.js`: the page and the headset
- `engine-metal.js`: the engine's own Metal for transforms and effect inputs. Generated; after the engine changes, run
  `python3 tools/copy_engine_metal.py` (`--check` only says whether it is up to date)

`?embed` shows only the picture, for a page that frames it, and `?spin=0.1` turns the scene by itself until it is touched.

Drag turns the scene, and scroll or pinch resizes it. In a headset, pinch or hold the trigger and move to turn it, use
both hands to resize it, and pinch once away from the menu to hide or show the menu. The menu's Detail row sets how sharp
the picture is: Auto keeps the headset's frame rate, and − and + set it by hand.

Where the headset follows the fingers (the page asks for `hand-tracking`), a middle finger pinched to its thumb and
moved changes the formula, as in the app: the left hand moves the formula's "… Min X, Y, Z" and the right hand its
"… Max X, Y, Z". That is the Kleinian's Fold Min and Fold Max. Those numbers reach the shader each frame (`held0`,
`held1`); every other number is still written into it. Resizing with both hands goes around the place between the
two pinches, and Reset puts the numbers back.

Ways of drawing that are still being compared have testing addresses of their own, each named for the drawing
interface it uses. `vr/testing.html` lists them. `vr/webgl2/` is the same viewer with switches in its address
(`?foveate=1`, `?flat=1`, `?steps=200`, `?smooth=0`, `?detail=0.5`) that act in VR. The published page, `vr/`,
takes none of them. The VR menu shows the frame time beside Detail, so two addresses can be compared on a headset.

A testing page also takes changes to a scene's own settings (`vr/overrides.js`: `steps=`, `hit=`, `iterations=`,
`colors=`, `transforms=0`, `shadows=0`, `ao=0`, `glow=0`, `fog=0`, `filter=0`), and on a flat screen it says under the
picture how long one picture takes at full detail. `testing.html` has a set of links that open Balanced with each one.

`vr/fragments/` is an engine of its own for WebGL 2. `shader.js` puts each scene's shader together from
fragments (space, march, light, finish), and `fragments/renderer.js` runs it on every second pixel each way, fills the gaps
whose four neighbours agree, and follows rays only in the others, which a depth buffer marks. `fragments/steady.js` chooses
Detail in VR by counting late frames instead of averaging them.
Its page fills the window and has a Full screen button, and the same templates draw on the flat screen and in VR. The settings of a testing page
(`overrides.js`) also go behind the scene's own address there, `fragments/#Scenes/Kettle_8FF3A67F.thresh&steps=88&glow=0`; changing one puts the
shader together again without loading the page again, and they stay when another scene is picked. On the flat screen it always draws every pixel, also while the scene moves, unless `detail=0.5` or the like says otherwise.

`vr/webgpu/` draws the same passes with WebGPU (`webgpu/renderer.js`). `webgpu/wgsl.js` turns the GLSL that
`shader.js` writes into WGSL in the page, with naga, the wgpu project's shader translator. `webgpu/glsl-to-wgsl.wasm`
is naga's GLSL reader and WGSL writer, built from `tools/glsl-to-wgsl`:

```sh
rustup target add wasm32-unknown-unknown
cd tools/glsl-to-wgsl && cargo build --release --target wasm32-unknown-unknown
cp target/wasm32-unknown-unknown/release/glsl_to_wgsl.wasm ../../vr/webgpu/glsl-to-wgsl.wasm
```

In VR it asks the session for the `webgpu` feature and draws through `XRGPUBinding`.

Animations (`.threshanim`) in the examples folder are listed with the scenes and play on both
stacks, flat and in a headset. The way from one keyframe to the next is one shader: the two
keyframes' shaders with `mix(a, b, morph)` written wherever a number differs (`vr/blend.js`),
so shapes, colors, glow and fog all move together and nothing switches half way. Timing, easing,
looping and ping-pong follow the app (`vr/animation-file.js`). Followed in straight pieces:
the Smooth (Spline) path. A testing page takes `?at=2.5` to hold an animation half way between
its third and fourth keyframes.

Not there: music, Linear Rail motion, added objects, and the
Difference of Gaussians outline. The page says what a scene has that it does not show.

`vr/performance.html` is the performance test. It runs one scene (A Space Ring Odyssey unless another is chosen)
on `webgl2/` and then `webgpu/` with `?perf=1`, which draws every frame at the screen's own resolution and full detail,
waits for the graphics device to finish each one, and reports pictures a second and the time to draw one. In VR,
`?perf=1` holds Detail at 100%. `?seconds=N` on the test page sets how long each stack runs, and any other switch in
its address goes to both stacks. Its Enter VR buttons run one stack each in a headset (WebGL 2 without edge smoothing,
to match WebGPU) and list each session when it ends.

`vr/browsers.html` is the browser check, for any phone or computer. It draws the scenes with WebGL 2 and WebGPU,
compares each picture with `vr/browsers-pictures.json`, times it at 1280 by 720, and offers the results to copy. It
sends nothing. `node tools/check_browsers.mjs chromium firefox Safari --scenes all` runs it in browsers on this computer.
After a change to how scenes look, or to a scene, write the pictures down again with
`node tools/check_browsers.mjs chromium --scenes all --stack webgl2 --time 0 --keep`. The workflow "Web viewer in other
browsers", started by hand, draws every scene in Chrome, Edge and Firefox on Windows and in Firefox on Linux. Its
machines have no graphics card, so it shows whether the formulas build and draw correctly there, not how fast.

The two stacks are kept doing the same work, so that a test compares the stacks and nothing else: the passes come
from one `shader.js`, and the headset's pacing, sharp middle and other switches from one `xr.js`. A speed-up goes into
both renderers in the same change. One difference cannot be closed: in VR a WebGL 2 layer has the browser's edge
smoothing unless `?smooth=0` asks otherwise, and a WebGPU layer never has it.

## The WebGPU engine, experimental

`engine/` is an engine of its own for WebGPU, beside the viewer in `vr/`. Its page is the experiment
`experiments/webgpu.html`. It has no WebGL 2 version. `engine.js` is the module and knows nothing of the page; `stages.js` writes its compute stages, in the order of
Threshold-engine's (clear, march, nearby, look); `controls.js` lists the Mac app's tabs, names and ranges; `page.js` is the page.

It shares the viewer's readers, `shader.js`'s distance function, and the translator to WGSL. What most sliders
move is read from buffers, so moving one compiles nothing. Iterations and the switches compile, and so do the lights of a scene
with a surface effect, but then only the look. A stage with nothing new to do does not run: a change of colour does not march
again. Detail > Metrics shows the time of each stage. A control changes the scene's file, which is then read again.

While the view moves, only the pixels that need it are followed: every second one each way, and then those whose four neighbours
differ. `between` in `engine.js` lists them, and the graphics device starts as much work as the list is long (indirect dispatch). The
law is the one of `vr/fragments/`. What is thinner than two pixels can be missing, so once the view rests every pixel is followed.
Over 42 heavier scenes it took 0.71 times as long as following every pixel (M1 Pro, 1280×720).

The small readout in the corner says how many pictures a second were finished, the time one took the graphics device, and its size,
which a drag lowers to keep the rate. A picture at rest is not drawn again, so then it says the time and size of a full one.

Where the browser can show WebGPU in VR (`XRGPUBinding`, and a headset that takes an immersive session: Safari on visionOS 26.2 and later),
the page has an Enter VR button and loads `headset.js`. Elsewhere neither is there. The session, the hands and the menu are the
viewer's, and each eye is drawn by this engine, as while the view moves. Tried only with a pretend headset so far.

The colours, the light and the grading are written once, in `vr/look.js`, for the viewer and for this engine. The viewer writes the
numbers into its shader, and the engine reads them from a buffer.

A picture that stands still is averaged over 16 frames, each with its rays at another place in their pixels, before the scene's
filters. While something moves there is one frame. Where two passes of a formula come equally near an orbit trap, the earlier one
gives the colour (`TIES` in `stages.js`): rounding used to pick between them, and a sharpening Convolution made grain of it.

Not there yet: Input, View, the controls of transforms and primitives, the layers of Grading, animations, VR.

What was measured on an M1 Pro: naga writes every `for` as an endless loop with its test inside. Metal's compiler then does not
unroll it, and the same rays cost up to twice as much. `vr/webgpu/loops.js` writes the loops back with a plain start and end, for
both WebGPU pages. Over 42 heavier scenes at 1280×720 the engine took 1.16 times as long as the WebGL 2 viewer before and 0.98 times
after. Bounds checks, compute stages against drawing, and the browser's relaxed math were each tried alone and cost next to nothing.
A number that a formula counts with is therefore written into the shader, and moving it compiles. Writing the others in gained nothing.
Handing idle slots new rays (subgroups and a shared counter) gained a quarter in Pastel and Pseudo Knightyan and nothing in most scenes.
Neither did following rays in rounds with the unfinished ones packed together, nor other block sizes than 16 and 4.
