# Motion, interaction, effects, shaders

Targets three.js r188.

## Idle and clip animation

```javascript
const timer = new THREE.Timer();
timer.connect(document);

function animate() {
  timer.update();
  const delta = timer.getDelta();
  mesh.rotation.y += delta * 0.4;
  mixer?.update(delta);
  renderer.render(scene, camera);
}
renderer.setAnimationLoop(animate);
```

Do not use `Clock`. Play glTF clips with `AnimationMixer` on the model root. Apply extra bone offsets **after** `mixer.update()`.

Honor reduced motion: skip idle spin and camera drift when `prefers-reduced-motion: reduce` matches.

## Product inspect and picking

```javascript
import { OrbitControls } from "three/addons/controls/OrbitControls.js";

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.update(timer.getDelta());
```

Use pointer events. Convert client coordinates with the canvas `getBoundingClientRect()`. Raycast loaded models with `intersectObject(root, true)`. Invisible proxy meshes can stand in for complex picks.

`TransformControls`: add `controls.getHelper()` to the scene, and disable orbit while dragging.

## Post effects

Use bloom only when emissive or bright highlights should glow. Keep mobile lighter.

WebGL, simple path:

```javascript
const renderer = new THREE.WebGLRenderer({ antialias: true, outputBufferType: THREE.HalfFloatType });
renderer.setEffects([bloomPass]);
renderer.render(scene, camera);
```

WebGL composer path: `RenderPass` → effects → `OutputPass` last. `SSAOPass` / `GTAOPass` / `SSRPass` were removed. Bake `aoMap` or use `n8ao` on WebGL; use TSL `ao()` / `ssao()` on WebGPU.

WebGPU: `RenderPipeline` + `pass()` + addon nodes from `three/addons/tsl/display/`. `bloom()` returns only the glow; add it to the scene color. After changing `outputNode`, set `renderPipeline.needsUpdate = true`.

## Custom look

Prefer built-in materials first. For a custom surface:

- WebGLRenderer: `ShaderMaterial` (leave `glslVersion` unset) and end the fragment shader with tone mapping and color-space includes.
- WebGPURenderer: TSL node materials from `three/webgpu` and nodes from `three/tsl`. Unlit effects use `MeshBasicNodeMaterial`. `ShaderMaterial` is not compatible.

Displace vertices on a subdivided mesh. On WebGPU, build `positionNode` from `positionLocal`.
