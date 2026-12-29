# Scene, light, materials, textures

Targets three.js r188.

## Renderer and loop

```javascript
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(width, height);
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFShadowMap;
```

WebGPU:

```javascript
import * as THREE from "three/webgpu";
const renderer = new THREE.WebGPURenderer({ antialias: true });
await renderer.init();
```

Use `renderer.setAnimationLoop`. On resize, update camera aspect, `updateProjectionMatrix()`, and renderer size. Dispose geometries, materials, and textures by traversing the tree; `mesh.dispose()` does not free those.

Import maps, when there is no bundler:

```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.188.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.188.0/examples/jsm/"
  }
}
</script>
```

WebGPU maps also need `three/webgpu` and `three/tsl`.

## Lighting mood

| Look | Setup |
|---|---|
| Clean product studio | Hemisphere fill + directional key, optional floor shadow |
| Soft window / strip | `RectAreaLight` (WebGL: `RectAreaLightUniformsLib.init()`) |
| Outdoor / large set | DirectionalLight; `SunLight` only for large outdoor scenes |
| Photoreal reflections | HDR equirect via `HDRLoader`, set `EquirectangularReflectionMapping`, assign `scene.environment` |

PBR metals look black with only a directional light. Add hemisphere, ambient, or an environment.

Shadows need three switches: `renderer.shadowMap.enabled`, `light.castShadow`, and mesh `castShadow` / `receiveShadow`. Widen a directional shadow camera if casters fall outside the default 5-unit box. Fight acne with `shadow.normalBias` (~0.02).

Dim or rotate an environment with `scene.environmentIntensity` and `scene.environmentRotation`. `material.envMapIntensity` does not scale `scene.environment`.

Do not add `LightProbe`; it lights nothing in r188. Use `LightProbeGridWebGL` / `LightProbeGrid` only when baked ambient is required.

## Materials

- Unlit graphic look: `MeshBasicMaterial`
- Default realistic: `MeshStandardMaterial` (`roughness`, `metalness`)
- Glass / water: `MeshPhysicalMaterial` with `transmission`, `thickness`, `ior`
- Car paint: physical `clearcoat`
- Fabric: physical `sheen`
- Toon: `MeshToonMaterial`

Color maps (`map`, `emissiveMap`) need `texture.colorSpace = THREE.SRGBColorSpace`. Normal, roughness, metalness, ao, and alpha maps keep `NoColorSpace`. After the first render, adding a map needs `material.needsUpdate = true`.

Thick lines: `Line2` + `LineMaterial`. Native lines stay 1 px.

## Geometry

Share geometries across meshes. Repeat the same object with `InstancedMesh`. Merge static scenery that shares a material. 3D extruded type: `TextGeometry` with `depth`, not `height`. For UI labels, prefer HTML labels over extruded text.

## Performance defaults

Cap pixel ratio at 2. Prefer one or two shadow-casting lights. Compile during load with `await renderer.compileAsync(scene, camera)`. Watch `renderer.info.render.calls` on WebGL.
