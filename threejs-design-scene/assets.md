# Models, HDR, and shipping size

Targets three.js r188. Import loaders from `three/addons/loaders/`.

## Load a glTF / GLB

PBR models render black without lights or `scene.environment`.

```javascript
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
import { DRACOLoader } from "three/addons/loaders/DRACOLoader.js";
import { KTX2Loader } from "three/addons/loaders/KTX2Loader.js";
import { MeshoptDecoder } from "three/addons/libs/meshopt_decoder.module.js";

const loader = new GLTFLoader()
  .setDRACOLoader(new DRACOLoader())
  .setMeshoptDecoder(MeshoptDecoder)
  .setKTX2Loader(new KTX2Loader().detectSupport(renderer));

const gltf = await loader.loadAsync("model.glb");
scene.add(gltf.scene);
```

Wire Draco, meshopt, and KTX2 whenever compressed files may appear. On WebGPU, call `detectSupport` after `await renderer.init()`.

Clone skinned models with `SkeletonUtils.clone()`, not `Object3D.clone()`.

## HDR environment

```javascript
import { HDRLoader } from "three/addons/loaders/HDRLoader.js";

const hdr = await new HDRLoader().loadAsync("studio.hdr");
hdr.mapping = THREE.EquirectangularReflectionMapping;
scene.environment = hdr;
scene.background = hdr; // optional
```

No PMREM step is required for an equirect file. `RGBELoader` is the old name.

If there is no HDR yet, `RoomEnvironment` is an acceptable studio stand-in.

## Compress before shipping

```bash
npx @gltf-transform/cli inspect model.glb
npx @gltf-transform/cli optimize model.glb model.opt.glb --compress meshopt --texture-compress webp --texture-size 2048
```

- `--compress` is `draco`, `meshopt`, or `quantize`. Texture codecs use `--texture-compress`.
- WebP/AVIF shrink download size. KTX2 shrinks GPU memory.
- Draco output needs `DRACOLoader`. Meshopt needs `MeshoptDecoder`. KTX2 needs `KTX2Loader`.
- In React, `npx gltfjsx model.glb --transform` can emit a component plus a compressed file.

## Other formats

USD/USDZ: `USDLoader`. PLY scans may need `Float64` attributes converted to `Float32`. Gaussian splats need WebGPURenderer.
