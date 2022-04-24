### 0.6.0 → 0.7.0
* The `physics` param of `WebGLEngine` and `Engine`'s constructor is removed, Please use `PhysicsManager.initialize()` to set the backend physics engine.
* Rename TextureCubeMap to TextureMap.
* `RenderColorTexture` and `RenderDepthTexture` are removed, the `colorTextures` and `depthTexture` of the `RenderTarget` need to adjust from `RenderColorTexture` and `RenderDepthTexture` to `Texture`.
