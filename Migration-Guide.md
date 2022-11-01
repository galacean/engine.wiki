### 0.8.0 → 0.9.0
* 

### 0.7.0 → 0.8.0
* Sprite region origin should adjust from letf-top to left-bottom https://github.com/oasis-engine/engine/pull/809
* Math library `cloneTo` has deleted, should use `copyFrom` instead https://github.com/oasis-engine/engine/pull/844
* Math library `setValue` has deleted, should use `set` instead https://github.com/oasis-engine/engine/pull/844
* `CameraClearFlags` has been modified `CameraClearFlags.DepthColor` ->`CameraClearFlags.All`, `CameraClearFlags.Depth` ->`CameraClearFlags.DepthStencil`  by @cptbtptpbcptdtptp in https://github.com/oasis-engine/engine/pull/843

### 0.6.0 → 0.7.0
* The `physics` param of `WebGLEngine` and `Engine`'s constructor is removed, Please use `PhysicsManager.initialize()` to set the backend physics engine.
* Rename TextureCubeMap to TextureMap.
* `RenderColorTexture` and `RenderDepthTexture` are removed, the `colorTextures` and `depthTexture` of the `RenderTarget` need to adjust from `RenderColorTexture` and `RenderDepthTexture` to `Texture`.

