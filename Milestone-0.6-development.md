Welcome to v0.6 development! Please read the [milestone development process specification](https://github.com/oasis-engine/engine/wiki/Milestone-development-process-specification-template) before you update this wiki.

⬜️:Todo  ✅:Done

**PM:** @yangfengzzz

## Development 9.07-11.3

|      | Products                                                     | Planning                                                     | Design<br />9.07 - 9.14 | development<br />9.15-10.19 | PR&CR<br />10.19-11.3 |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ | ----------------------- | --------------------------- | --------------------- |
|      | **[Engine](https://github.com/oasis-engine/engine/milestone/4)** @GuoLei1990 | [AnimatorStateScript](https://github.com/oasis-engine/engine/issues/482) |                         |                             |                       |
|      |                                                              | [Split PBRMaterial and PBRSpecular Shader](https://github.com/oasis-engine/engine/issues/481) |                         |                             |                       |
|      |                                                              | [Support HDR Texture](https://github.com/oasis-engine/engine/issues/295) |                         |                             |                       |
|      |                                                              | [Physical raycast](https://github.com/oasis-engine/engine/issues/386) |                         |                             |                       |
|      |                                                              | [Physical trigger](https://github.com/oasis-engine/engine/issues/33) | ✅                       |                             |                       |
|      |                                                              | [Script function for physical response](https://github.com/oasis-engine/engine/issues/378) |                         |                             |                       |
|      |                                                              | [Add `InputManager`](https://github.com/oasis-engine/engine/issues/394) | ✅                       |                             |                       |
|      |                                                              | [Asset file](https://github.com/oasis-engine/engine/issues/512) |                         |                             |                       |
|      |                                                              | [Text](https://github.com/oasis-engine/engine/issues/495)    |                         |                             |                       |
|      |                                                              | [support more uv channel and color](https://github.com/oasis-engine/engine/issues/495) | -                       |                             |                       |
|      |                                                              | [add createCapsule in PrimitiveMesh ](https://github.com/oasis-engine/engine/issues/444) | -                       |                             |                       |
|      |                                                              | [The default rotation value of plane primitive mesh](https://github.com/oasis-engine/engine/issues/412) | -                       |                             |                       |
|      |                                                              | [sprite clone is invalid](https://github.com/oasis-engine/engine/issues/486) | -                       |                             |                       |
|      | **[Editor](https://github.com/oasis-engine/editor/milestones)** @czizzy | [monorepo](https://github.com/oasis-engine/editor/issues/210) |                         |                             |                       |
|      |                                                              | [data management](https://github.com/oasis-engine/editor/issues/149) |                         |                             |                       |
|      |                                                              | [schema refactor](https://github.com/oasis-engine/editor/issues/91) |                         |                             |                       |
|      |                                                              | [add server log](https://github.com/oasis-engine/editor/issues/78) |                         |                             |                       |
|      |                                                              | [Add statistics](https://github.com/oasis-engine/editor/issues/105) |                         |                             |                       |
|      |                                                              | [Editor To Yuyan Version 1](https://github.com/oasis-engine/editor/issues/108) |                         |                             |                       |
|      |                                                              | [Gizmo improvement ](https://github.com/oasis-engine/editor/issues/111) |                         |                             |                       |
|      |                                                              | [opt OrbitControl and OrthoControl](https://github.com/oasis-engine/editor/issues/101) |                         |                             |                       |
|      | Second library                                               | **[Spine](https://github.com/oasis-engine/engine-spine/milestone/3)**  @johanzhu |                         |                             |                       |
|      |                                                              | **[Lottie](https://github.com/oasis-engine/engine-lottie/milestone/3)** @eyworldwide |                         |                             |                       |
|      |                                                              | **[Mars](https://code.alipay.com/zbr80259/Oasis-Mars)** @singlecoder |                         |                             |                       |
|      | Others                                                       | **[Unit test](https://github.com/oasis-engine/engine/issues/507)** @gz65555 |                         |                             |                       |
|      |                                                              | **[Playground](https://github.com/oasis-engine/oasis-engine.github.io/issues/294)** @zhuxudong | -                       |                             |                       |
|      |                                                              | **[Document](https://github.com/oasis-engine/editor/milestones)** @cptbtptpbcptdtptp | -                       |                             |                       |
|      |                                                              | **[Official website](https://github.com/oasis-engine/engine-spine/milestone/3)**  @eyworldwide | -                       |                             |                       |
|      | **[Article](https://github.com/oasis-engine/engine-lottie/milestone/3)** @GuoLei1990 | 《Oasis InputManager Implementation》@cptbtptpbcptdtptp<br>《Oasis Physics Second: Multi-backend design and implementation》@yangfengzzz<br>《Oasis Text implementation》@singlecoder<br/>《Oasis IBL Baker》@zhuxudong<br/>《Oasis HDR Texture》@zhuxudong<br/> | -                       | -                           | -                     |




## Release 11.3-11.10

| Products                                                     | Alpha version | Alpha  test                                                  | Stable version | Stable test                                                  | Officially released                       |
| ------------------------------------------------------------ | ------------- | ------------------------------------------------------------ | -------------- | ------------------------------------------------------------ | ----------------------------------------- |
| **[Engine](https://github.com/oasis-engine/engine/milestone/4)** @GuoLei1990 |               | ⬜️ Performance                                                |                |                                                              | ⬜️ Publish logs                            |
| **Spine** @johanzhu                                          |               |                                                              |                |                                                              | -                                         |
| **Lottie**  @eyworldwide                                     |               |                                                              |                |                                                              | -                                         |
| **Mars** @singlecoder                                        |               |                                                              |                |                                                              | -                                         |
| **Editor** @czizzy                                           |               | ⬜️ User flow check @czizzy<br>⬜️ Features check @czizzy<br>⬜️ Script API tips check @gz65555<br>⬜️ Mars function check @singlecoder<br>⬜️ Spine function check @johanzhu<br>⬜️ Lottie function check @eyworldwide |                | ⬜️ User flow check @czizzy<br/>⬜️ Features check @czizzy<br/>⬜️ Script API tips check @gz65555<br/>⬜️ Mars function check @singlecoder<br/> ⬜️ Spine function check @johanzhu<br/>⬜️ Lottie function check @eyworldwide |                                           |
| **Documents** @cptbtptpbcptdtptp                             | -             |                                                              | -              |                                                              |                                           |
| **Playground** @zhuxudong                                    | -             |                                                              | -              |                                                              |                                           |
| **GLTF Viewer** @zhuxudong                                   | -             |                                                              | -              |                                                              |                                           |
| **[Official website](https://github.com/oasis-engine/engine-spine/milestone/3)**  @eyworldwide | -             |                                                              | -              |                                                              |                                           |
| **[create-oasis-app](https://github.com/oasis-engine/create-oasis-app)** @gz65555 | -             | -                                                            | -              |                                                              | -                                         |
| **Blogs** @singlecoder                                       | -             | -                                                            | -              | -                                                            | ⬜️ Zhihu<br>⬜️ Juejin<br> ⬜️ WeChat<br>⬜️ ATA |

|      |      |      |      |      |      |
| ---- | ---- | ---- | ---- | ---- | ---- |
|      |      |      |      |      |      |
|      |      |      |      |      |      |
|      |      |      |      |      |      |
|      |      |      |      |      |      |
|      |      |      |      |      |      |
|      |      |      |      |      |      |
|      |      |      |      |      |      |
|      |      |      |      |      |      |
|      |      |      |      |      |      |
|      |      |      |      |      |      |
|      |      |      |      |      |      |