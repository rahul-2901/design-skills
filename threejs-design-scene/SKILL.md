---
name: threejs-design-scene
description: >-
  Turns designer requests for beautiful 3D web and mobile-web scenes into
  current three.js r188 work. Reads visual language (product viewer, 3D hero,
  lighting mood, glass, metal, bloom, orbit, hotspots, configurator, AR) and
  picks the needed three.js techniques automatically. Use when designing or
  building 3D websites, product configurators, WebGL heroes, model viewers,
  lighting, materials, post effects, or when the user asks for a premium,
  cinematic, or interactive 3D scene without naming a skill, renderer, or API.
---

# Three.js design scene

The user is often a designer. They describe look and feel. They do not name three.js skills, loaders, or APIs. **You choose the techniques.** Never ask which three.js skill, renderer, or plugin to use.

Three.js is for **browser 3D**: websites, web apps, and mobile web. It is not for native Flutter, SwiftUI, or Jetpack Compose. If the project is native mobile, say so and use that platform’s 3D tools.

If the request is 2D UI motion (fade, stagger, scroll story) and not a 3D scene, use [gsap-design-motion](../gsap-design-motion/SKILL.md). If it needs a visual system, palette, type, or style direction, use [ui-ux-pro-max](../ui-ux-pro-max/SKILL.md). If the user already chose another 3D library, keep that library.

Target **three.js r188** (`three@0.188`). Use current APIs: `Timer` not `Clock`, `HDRLoader` not `RGBELoader`, `three/addons/` not `three/examples/jsm/`, `renderer.setAnimationLoop` not a manual `requestAnimationFrame` loop.

## 1. Read the request

Extract, from words, screenshots, Figma, or the page:

- What the 3D thing is: product, character, environment, abstract hero, particles
- Mood: studio, luxury, playful, cinematic, technical, AR-on-a-table
- Interaction: orbit, hover, click hotspot, drag, scroll-driven camera, VR/AR
- Surface: desktop web, mobile web, or both
- Stack: vanilla, React / Next, or unknown
- Assets: none yet, a `.glb`, textures, HDR, fonts

If mood or interaction is missing, pick sensible defaults. Do not block on questions a designer cannot answer in API terms. Ask only when the visual outcome would otherwise be wrong (for example: product viewer vs full-screen cinematic scene).

## 2. Pick techniques yourself

Apply every row that matches. Combine them. Do not wait for the user to name a row.

| Designer intent | You use |
|---|---|
| Any new 3D page, canvas, or hero | Scene, camera, renderer, tone mapping, resize, `Timer`, cleanup |
| Realistic product, studio, or PBR look | `MeshStandardMaterial`, lights or `scene.environment`, ACES tone mapping |
| Glass, car paint, fabric, soap-bubble, brushed metal | `MeshPhysicalMaterial` |
| Soft studio light, sun, window light, HDR reflections | Directional / hemisphere / RectAreaLight, or HDR environment |
| Load a model, `.glb`, or `.gltf` | GLTFLoader, Draco / meshopt / KTX2 as the file requires |
| Shrink a heavy model before shipping | gltf-transform optimize, then matching loaders |
| Spin, bob, play a model animation, morph a face | `Timer` loop, AnimationMixer, morph targets |
| Orbit, hover, click, drag, product inspect | OrbitControls, raycaster or R3F pointer events |
| Glow, bloom, depth of field, film look | Post-processing (WebGL composer or WebGPU `RenderPipeline`) |
| Custom look: dissolve, ripple, gradient shader | TSL node materials on WebGPURenderer; ShaderMaterial only on WebGL |
| Names, prices, hotspots, tooltips on objects | CSS2D labels, or drei `Html` in React |
| Many copies of the same object, particles, 3D text | InstancedMesh, sprites / compute, TextGeometry or labels |
| Objects fall, collide, or a character walks | Rapier physics |
| Music, 3D sound, audio-reactive visuals | AudioListener, PositionalAudio, analyser |
| Headset or phone AR | WebXR, XRButton, rig, hit-test for AR |
| Download GLB, print STL, iPhone AR USDZ, screenshot | Matching exporter |
| Scene is slow, hot, or janky on a phone | Performance: pixel-ratio cap, draw calls, KTX2, fewer shadows |
| React / Next.js | React Three Fiber + drei |

Read [scene.md](scene.md) for setup, light, materials, and textures. Read [assets.md](assets.md) when loading or compressing models. Read [motion.md](motion.md) for animation, interaction, effects, and shaders. Read [react.md](react.md) when the stack is React. Read [extras.md](extras.md) for labels, physics, audio, XR, and export.

## 3. Defaults that feel designed

Use these unless the brief says otherwise.

- Renderer: `WebGLRenderer` for a simple product viewer or mobile-web scene. Use `WebGPURenderer` when the brief needs custom shading, AO, compute particles, or WebGPU post effects. Await `renderer.init()` before any other WebGPU use. Set `scene.background`; the WebGPU canvas starts transparent.
- Tone mapping: `ACESFilmicToneMapping`, exposure `1`. Leave `outputColorSpace` at sRGB.
- Pixel ratio: `Math.min(window.devicePixelRatio, 2)`.
- Camera: product viewer `fov` 35–50; cinematic hero 50–60. Keep near/far tight enough for depth precision.
- Materials: lit PBR needs lights or `scene.environment`. Color maps use `SRGBColorSpace`. Scalar maps stay `NoColorSpace`.
- Lighting: start with hemisphere fill + one directional key, or an HDR environment. Dim fill when an environment is present. Shadows: renderer on, light `castShadow`, mesh `castShadow`, floor `receiveShadow`. Use `PCFShadowMap`, not `PCFSoftShadowMap`.
- Motion: `const timer = new THREE.Timer(); timer.connect(document);` then `timer.update()` first in the loop. Drive spin with `timer.getDelta()`.
- Interaction: OrbitControls with damping; call `controls.update(timer.getDelta())`. Pointer events, not separate mouse and touch handlers.
- Mobile: fewer shadow casters, no heavy bloom/AO unless asked, shorter pixel ratio, simpler environment.
- Honor `prefers-reduced-motion: reduce` by freezing idle spin and camera drift.
- Imports: `three` and `three/addons/...`. Pin CDN maps to `three@0.188.0` when there is no bundler.

```javascript
import * as THREE from "three";
import { OrbitControls } from "three/addons/controls/OrbitControls.js";
import { RoomEnvironment } from "three/addons/environments/RoomEnvironment.js";

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x111318);
scene.environment = new THREE.PMREMGenerator(renderer).fromScene(new RoomEnvironment(), 0.04).texture;

const camera = new THREE.PerspectiveCamera(40, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(2.4, 1.4, 3.2);

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;

const timer = new THREE.Timer();
timer.connect(document);

function animate() {
  timer.update();
  controls.update(timer.getDelta());
  renderer.render(scene, camera);
}
renderer.setAnimationLoop(animate);
```

## 4. Build order

1. Confirm the project is web or mobile web. Install `three` (and R3F/drei if React) if missing.
2. Map the brief with the table in section 2. Load only the reference files you need.
3. Build the scene so a still frame already looks designed: light, material, camera, background.
4. Add motion, interaction, labels, and effects only if the brief needs them.
5. Cap pixel ratio, dispose on teardown, and keep mobile cheaper than desktop.
6. Check the result in the browser if you can: load, resize, orbit, tap, reduced motion.

## 5. Talk to the designer

Describe the result in design language: lighting mood, material feel, camera, what happens on hover or tap, and how it behaves on a phone. Do not quiz them on renderer or loader names. Mention an API only if they ask how it was built.

## Do not

- Ask the user to pick among threejs-fundamentals, threejs-lighting, threejs-loaders, or other three.js skill names
- Use three.js in native app code
- Use deprecated r188 APIs: `Clock`, `RGBELoader`, `PCFSoftShadowMap`, `SSAOPass`, `LightProbe`, `three.min.js`, `three/examples/jsm/`
- Leave a PBR model unlit (it renders black)
- Forget resize handling, or skip dispose when tearing down a scene
