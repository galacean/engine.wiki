> The total time of the milestone is 8 weeks, divided into three stages: planning, development, and release. PM controls the overall rhythm and process, and the person in charge of the module controls the details.

![image.png](https://gw.alipayobjects.com/mdn/rms_7c464e/afts/img/A*_7F1Q5avNQAAAAAAAAAAAAAAARQnAQ)



![image.png](https://gw.alipayobjects.com/mdn/rms_7c464e/afts/img/A*3p9JQqamoxEAAAAAAAAAAAAAARQnAQ)

![image.png](https://gw.alipayobjects.com/mdn/rms_7c464e/afts/img/A*qbVHQYK4DzYAAAAAAAAAAAAAARQnAQ)

**PM:** @yangfengzzz

- [ ] [Playground planning](https://github.com/oasis-engine/playground/milestones) @zhuxudong
- [ ] [Document planning](https://github.com/oasis-engine/oasis-engine.github.io/milestone/2) @cptbtptpbcptdtptp
- [ ] [Official website planning](https://github.com/oasis-engine/oasis-engine.github.io/issues) @eyworldwide
- [ ] [Unit test](https://github.com/oasis-engine/engine/issues/507) acceptance @gz65555
- [ ] [Article planning](https://yuque.antfin-inc.com/oasis3d/qgxpw6) @GuoLei1990

| Products                                                     | Issues                                                       | Design (9.07 - 9.14) | Coding(9.15-10.27) | PR & CR(10.28-11.10) | Release（Alpha） | Pre-release regression testing |      |
| ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------- | ------------------ | -------------------- | ---------------- | ------------------------------ | ---- |
| **[Engine](https://github.com/oasis-engine/engine/milestone/4)** @GuoLei1990 | [AnimatorStateScript](https://github.com/oasis-engine/engine/issues/482) |                      |                    |                      |                  |                                |      |
|                                                              | [Split PBRMaterial and PBRSpecular Shader](https://github.com/oasis-engine/engine/issues/481) |                      |                    |                      |                  |                                |      |
|                                                              | [Support HDR Texture](https://github.com/oasis-engine/engine/issues/295) |                      |                    |                      |                  |                                |      |
|                                                              | [Physical raycast](https://github.com/oasis-engine/engine/issues/386) |                      |                    |                      |                  |                                |      |
|                                                              | [Physical trigger](https://github.com/oasis-engine/engine/issues/33) |                      |                    |                      |                  |                                |      |
|                                                              | [Script function for physical response](https://github.com/oasis-engine/engine/issues/378) |                      |                    |                      |                  |                                |      |
|                                                              | [Component dependency to manager the relation between them](https://github.com/oasis-engine/engine/issues/479) |                      |                    |                      |                  |                                |      |
|                                                              | ~~[Asynchronous initialization of Engine](https://github.com/oasis-engine/engine/issues/411)~~ | ✅                    |                    |                      |                  |                                |      |
|                                                              | [Add `InputManager`](https://github.com/oasis-engine/engine/issues/394) |                      |                    |                      |                  |                                |      |
|                                                              | [Text](https://github.com/oasis-engine/engine/issues/189)    |                      |                    |                      |                  |                                |      |
|                                                              | [add createCapsule in PrimitiveMesh ](https://github.com/oasis-engine/engine/issues/444) |                      |                    |                      |                  |                                |      |
|                                                              | [The default rotation value of plane primitive mesh](https://github.com/oasis-engine/engine/issues/412) |                      |                    |                      |                  |                                |      |
|                                                              | [sprite clone is invalid](https://github.com/oasis-engine/engine/issues/486) |                      |                    |                      |                  |                                |      |
| **[Editor](https://github.com/oasis-engine/editor/milestones) **@czizzy |                                                              |                      |                    |                      |                  |                                |      |
| **Libs**                                                     | [Spine](https://github.com/oasis-engine/engine-spine/milestone/3) @johanzhu |                      |                    |                      |                  |                                |      |
|                                                              | [Lottie](https://github.com/oasis-engine/engine-lottie/milestone/3) @eyworldwide |                      |                    |                      |                  |                                |      |
|                                                              | [Mars](https://code.alipay.com/zbr80259/Oasis-Mars) @singlecoder |                      |                    |                      |                  |                                |      |



****

# Release





> Release milestones, please check ✅ after each release person in charge completes.

### Release pre-release version 

> Publish pre-release npm packages and prepare pre-release content. During the development phase, link local debugging is usually used. After the alpha version of the npm package is released, the real npm workflow can be used for testing.

Release Engine alpha version npm package @GuoLei1990

- [ ] NPM

Release Spine alpha npm package @johanzhu

- [ ] NPM

Release the Lottie alpha npm package @eyworldwide

- [ ] NPM

Release Mars alpha npm package @singlecoder

- [ ] NPM

- [ ] Prepare the Editor alpha version @czizzy



### Pre-release regression testing

> Regression testing and inspection of the milestone functions and content of the pre-release version. Please fix it in time after finding the BUG.

**Engine:** 

- [ ] Performance check @GuoLei1990

**Editor:** 

- [ ] User flow check @czizzy
- [ ] Features check @czizzy
- [ ] Script API tips check @gz65555

**Editor‘s second party library:**

- [ ] Mars function check @singlecoder
- [ ] Spine function check @johanzhu
- [ ] Lottie function check @eyworldwide

**Official website:**

- [ ] Official website function check in dev branch @eyworldwide
- [ ] PlayGround case check @zhuxudong
- [ ] Documents and case checks in documents  @cptbtptpbcptdtptp
- [ ] GLTF Viewer @zhuxudong



### Release stable version

> elease the stable version of the npm package and prepare the official version of the content. Prepare the final release content.

Release Engine stable version package @GuoLei1990

- [ ] NPM
- [ ] CDN

Release Spine stable version package @johanzhu

- [ ] NPM
- [ ] CDN

Release Lottie stable version package @eyworldwide

- [ ] NPM
- [ ] CDN

Release Mars stable version package @singlecoder

- [ ] NPM
- [ ] CDN

- [ ] Prepare Editor stable version @czizzy



### Stable version regression test

> Regression test and check on the milestone functions and content of the official version. The last process to ensure the normal release of the engine.

**Editor:** 

- [ ] User flow check @czizzy
- [ ] Features check @czizzy
- [ ] Script API tips check @gz65555

**Editor‘s second party library:**

- [ ] Mars function check @singlecoder
- [ ] Spine function check @johanzhu
- [ ] Lottie function check @eyworldwide

**Official website:**

- [ ] Official website function check in dev branch @eyworldwide
- [ ] PlayGround case check @zhuxudong
- [ ] Documents and case checks in documents  @cptbtptpbcptdtptp
- [ ] GLTF Viewer @zhuxudong

**Tool:** 

- [ ] [create-oasis-app](https://github.com/oasis-engine/create-oasis-app) @gz65555



### Officially released

- [ ] Publish logs @GuoLei1990
- [ ] Online the official version of the editor @czizzy
- [ ] Online official website @eyworldwide
- [ ] Blog publish-Zhihu @singlecoder
- [ ] Blog publish-Nuggets @singlecoder
- [ ] Blog publish-WeChat @singlecoder
- [ ] Blog publish-ATA @singlecoder