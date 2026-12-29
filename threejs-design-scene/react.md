# React Three Fiber

Targets `@react-three/fiber` 9.8 and `@react-three/drei` 10.7. The canvas parent needs a height.

```jsx
import { Canvas, useFrame } from "@react-three/fiber";
import { OrbitControls, useGLTF } from "@react-three/drei";
import { Suspense, useRef } from "react";

function Model(props) {
  const { scene } = useGLTF("/model.glb");
  return <primitive object={scene} {...props} />;
}

export default function Viewer() {
  return (
    <Canvas shadows="percentage" camera={{ position: [2.4, 1.4, 3.2], fov: 40 }}>
      <color attach="background" args={["#111318"]} />
      <hemisphereLight intensity={0.6} />
      <directionalLight position={[3, 4, 2]} intensity={2} castShadow />
      <Suspense fallback={null}>
        <Model />
      </Suspense>
      <OrbitControls makeDefault />
    </Canvas>
  );
}
```

- Use `shadows="percentage"`. Avoid `shadows` / `shadows="soft"`; they warn on r188.
- Mutate refs inside `useFrame`. Do not `setState` every frame.
- Pointer handlers (`onClick`, `onPointerOver`) go on meshes or groups.
- `useGLTF` / `useTexture` need a `Suspense` boundary. Preload with `useGLTF.preload`.
- Clone skinned copies with `SkeletonUtils.clone`.
- Labels: drei `Html`. drei `Text` is WebGL-only and breaks WebGPU.
- WebGPU Canvas: `gl={async (props) => { const r = new THREE.WebGPURenderer(props); await r.init(); return r; }}` and `extend(THREE)` from `three/webgpu`.
- Fiber already applies ACES tone mapping unless the Canvas is `flat`.
