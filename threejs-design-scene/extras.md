# Labels, physics, audio, XR, export

Use these only when the brief asks for them.

## Labels and hotspots

| Need | Use |
|---|---|
| Name, price, tooltip, button | `CSS2DObject` + `CSS2DRenderer` |
| Webpage or video on a surface | `CSS3DObject` |
| Label that must hide behind geometry, or appear in VR / screenshots | Sprite with a canvas texture |
| Extruded sign | `TextGeometry` |

CSS labels sit on top of the canvas. Set the overlay to `pointer-events: none`, then `pointer-events: auto` on clickable labels. Hide occluded CSS labels with a camera-to-label ray. Remove the `CSS2DObject` itself or the HTML stays on the page. Toggle `label.visible`, not `element.style.display`.

## Physics

three.js has no built-in physics. For a quick fall/collide demo, `RapierPhysics` from `three/addons/physics/RapierPhysics.js`. Floors must be boxes, not planes. The addon ignores `mesh.scale` and parent transforms.

For a real scene, use `@dimforge/rapier3d-compat`, `await RAPIER.init()`, fixed 1/60 steps, and interpolate for render. Character walking uses Rapier’s character controller.

## Audio

Browsers block autoplay. Resume `listener.context` on a click or tap. Attach one `AudioListener` to the camera. Use `Audio` for music and UI, `PositionalAudio` for sounds that live on objects. Pause the context when the tab hides.

## VR and AR

Needs `https` or `localhost`. Set `renderer.xr.enabled = true` and use `renderer.setAnimationLoop`. Move a rig group, not the headset camera. AR placement uses hit-test; with `ARButton`, y = 0 is not the real floor. For WebXR on WebGPURenderer, force the WebGL 2 backend unless the session supports WebGPU.

## Export

| Ask | Exporter |
|---|---|
| Download the configured product | `GLTFExporter.parseAsync(mesh, { binary: true })` |
| 3D print | `STLExporter`; convert metres to millimetres and Y-up to Z-up |
| iPhone AR Quick Look | `USDZExporter` with `quickLookCompatible: true` |
| Screenshot | `toBlob` in the same task as `render()` |

Export the object, not the whole scene. Pass animation clips into glTF export. Shader and node-material looks do not survive glTF; bake textures first.
