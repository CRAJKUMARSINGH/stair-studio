# 3D viewport of Open Stair Studio

The viewport uses the renderer of Open BIM Suite v2026.47.5, pinned to commit `a4747e63067524900f51dc409d4967295b438ebd`. The Rust crate builds with wgpu 27.0.1 for WebGPU and WebGL2. The Svelte workspace and the Tauri webview load the same local WebAssembly module. [Open BIM Suite v2026.47.5](https://github.com/OpenAEC-Foundation/open-bim-suite/tree/a4747e63067524900f51dc409d4967295b438ebd)

## Origin

| Component | Implementation |
| --- | --- |
| Z-up camera | `upstream/camera.rs` is the original source. Camera stance, projection, orbit, pan, cursor zoom and fitting use the published methods. |
| GPU shader | `upstream/scene.wgsl` is the original source. The vertex layout, uniforms and bindings match the model, glass and line passes. |
| Render pipeline | `src/pipeline.rs` is adapted from `src/viewport/render.rs`. The three passes use the same shader entry points, depth test, edge bias, transparent blending and 4× MSAA. |
| Canvas and parametric stair geometry | `src/lib.rs` binds the scene to a browser canvas and replaces the iced render target. `../src/viewport-mesh.js` triangulates the parts, including concave and sloping faces, and supplies them in metres. The active stair provides the walking direction for the opening view. |
| Material display | The geometry follows the parametric outer contour of the treads, stair stringers and landings. Glass uses the transparent shader pass; CLT and steel get their own surface colour. Grid openings, individual CLT laminations and bearing details are not modelled in the part geometry. |

The original camera and shader were checked byte for byte against the pinned version. The adaptations to the renderer and the canvas adapter fall under LGPL-3.0-or-later. Attribution and licence are included in the desktop and web distributions. [Original viewport source](https://github.com/OpenAEC-Foundation/open-bim-suite/tree/a4747e63067524900f51dc409d4967295b438ebd/src/viewport)

## Controls

| Action | Control |
| --- | --- |
| Rotate around the target | Drag with the left mouse button, Shift + middle button or one finger |
| Pan | Drag with the middle or right mouse button, Shift + left mouse button or move two fingers |
| Zoom to the cursor | Mouse wheel or pinch with two fingers |
| Fit the whole stair | Fit or F with focus on the model |
| Restore isometric view | Home with focus on the model |
| Choose a view | Click a plane, edge or corner of the ViewCube at the top right. Drag on the cube to rotate freely. |
| Switch projection | Use the lens next to the cube for perspective or orthographic projection. |
| Cut locally | Click **Section box** at the top left. Drag one of the six plane handles, or open **Set section planes** and enter the minimum and maximum position in millimetres. |
| Sloping plan direction | Drag the rotation handle or enter an angle in degrees under **Rotation about Z**. |
| Rotate or zoom with keys | Arrow keys and +/− with focus on the model |

The host draws on request. A tab switch and a model change preserve the camera. On GPU loss, the host reopens the surface with the same camera position. A problem with both backends is reported in the display; the user can reopen the session.

The section box works on the active 3D model, including a single isolated part. The six planes cut surfaces, glass and contour lines. The material section follows the triangles of every part, including milling grooves and concave profiles. The box remembers its position when switched off and on and after stepping out to the plan. **Restore model bounds** fits the active model again. Project files and production exports contain the complete stair.

## Build and test

The generated files `src/viewport-wasm/stair_viewport.js` and `stair_viewport_bg.wasm` belong with the source tree. A normal `npm ci` and `npm run build` build the application with these files. The Rust build step is needed when the renderer changes. Run the following commands from the project root. The source was built with Rust 1.99, wasm-pack 0.15.1 and the versions from `viewport/Cargo.lock`.

```sh
rustup target add wasm32-unknown-unknown
cargo install wasm-pack --version 0.15.1 --locked
node scripts/build-viewport.mjs
npm run build
```

The viewport regression uses Edge, Playwright and Pillow. Start the application and then run `python scripts/verify-viewport.py http://127.0.0.1:5198`. The test reads the pixels of the canvas, checks the camera during orbit/pan/cursor zoom, switches tab and window size, and repeats the actions with WebGPU disabled. The WebGL2 test breaks the actual context via `WEBGL_lose_context` and checks the restored display.
