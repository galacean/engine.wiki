Welcome to v1.4 development! 

## Engine

**PM:** [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)	**Editor 负责人:** [@gz65555](https://github.com/orgs/galacean/people/gz65555) <span style="font-size: 12px;">🔴 高优先级 🟡 中优先级 🟢 低优先级</span>

### 渲染小组

负责人： [@zhuxudong](https://github.com/orgs/galacean/people/zhuxudong)

#### Shader

**关键链路**

-  [ ] 🔴 ShaderLab 优化解析库优化，包括性能、结构和代码整洁度等 [#2354](https://github.com/galacean/engine/issues/2354) [@SwayYan](https://github.com/Sway007)
-  [ ] 🔴 `#include` 的引擎内置 Shader 代码段在编辑器 [#2665](https://github.com/galacean/editor/issues/2665)  [@SwayYan](https://github.com/Sway007)
- [ ] 🔴 `MRT` 语法缺失 [#2373](https://github.com/galacean/engine/issues/2373) [@SwayYan](https://github.com/Sway007)
-  [ ] 🟢 引擎所有内置 Shader 迁移到 ShaderLab 版本 [#2353](https://github.com/galacean/engine/issues/2353) [@SwayYan](https://github.com/Sway007)

**体验提升**

-  [x] 🔴 Shader Custom UI，新增自定义 Shader UI 的机制（并支持 Hover Info 和双语）[#2877](https://github.com/galacean/editor/issues/2877) [@SwayYan](https://github.com/Sway007)
-  [x] 🔴 Shader 报错提示优化 [#2248](https://github.com/galacean/engine/issues/2248) [@SwayYan](https://github.com/Sway007)
-  [ ] 🟡 Shader 名字分类 [#2878](https://github.com/galacean/editor/issues/2878) [@SwayYan](https://github.com/Sway007)

**功能增强**

- [x] 🔴 薄膜干涉转为内置，并支持相应的 glTF 插件 [#2347](https://github.com/galacean/engine/issues/2347) [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)
- [ ] 🔴 PBR  Shader 新增 Sheen，并支持相应的 glTF 插件 [#2348](https://github.com/galacean/engine/issues/2348) [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)
- [ ] 🟢 PBR  新增 Volume ，并支持相应的 glTF 插件 [#2351](https://github.com/galacean/engine/issues/2351) [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)
- [ ] 🟡 重构 Specular 算法，并支持相应 glTF 插件 [#2349](https://github.com/galacean/engine/issues/2349) [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)

#### Post-processing

- [ ] 🔴 后处理框架开放 [#2346](https://github.com/galacean/engine/issues/2346) [@zhuxudong](https://github.com/orgs/galacean/people/zhuxudong)
- [ ] 🔴 ~~新增 FXAA 抗锯齿 [#2350](https://github.com/galacean/engine/issues/2350) [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)~~



### 2D 小组

负责人： [@singlecoder](https://github.com/orgs/galacean/people/singlecoder)

- [x] 🔴 重构 Mask Layer 管理并且解决修改材质属性导致的冲突问题 [#2052](https://github.com/galacean/engine/issues/2052) [#2341](https://github.com/galacean/engine/issues/2341) [@singlecoder](https://github.com/orgs/galacean/people/singlecoder)
- [ ] 🟡 ~~文本支持字符间的间距 [@singlecoder](https://github.com/orgs/galacean/people/singlecoder)~~
- [ ] 🟡 ~~Font Atlas 支持动态扩纹理尺寸 [@singlecoder](https://github.com/orgs/galacean/people/singlecoder)~~

#### GUI

- [ ] 🔴 GUI 基建 - 交互系统 [#2054](https://github.com/galacean/engine/issues/2054) [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- [ ] 🔴 UI 组件 - UIImage [#2057](https://github.com/galacean/engine/issues/2057) [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- [ ] 🔴 UI 组件 - UIText [#2056](https://github.com/galacean/engine/issues/2056) [@singlecoder](https://github.com/orgs/galacean/people/singlecoder)
- [ ] 🟡 ~~UI 组件 - UIMask [@singlecoder](https://github.com/orgs/galacean/people/singlecoder)~~
- [ ] 🔴 UI 组件 - UIButton [#2058](https://github.com/galacean/engine/issues/2058) [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- [ ] 🔴 ~~UI 组件 - UIWidget [#2055](https://github.com/galacean/engine/issues/2055) [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)~~

#### Spine

- [x] 🔴 Spine 基础 API 调整 [#109](https://github.com/galacean/engine-spine/issues/109) [@johanzhu](https://github.com/orgs/galacean/people/johanzhu)
- [x] 🔴 支持预乘模式 [#106](https://github.com/galacean/engine-spine/issues/106) [@johanzhu](https://github.com/orgs/galacean/people/johanzhu)
- [x] 🔴 编辑器上传支持多骨骼对应相同 Atlas [@johanzhu](https://github.com/orgs/galacean/people/johanzhu) [#2871](https://github.com/galacean/editor/issues/2871) 
- [x] 🔴 支持单独上传 Atlas 文件 [@johanzhu](https://github.com/orgs/galacean/people/johanzhu) [#2883]
(https://github.com/galacean/editor/issues/2883)
- [ ] 🔴 Benchmark 补充 [#108](https://github.com/galacean/engine-spine/issues/108) [@johanzhu](https://github.com/orgs/galacean/people/johanzhu)
- [ ]  🔴 动态换肤  [@johanzhu](https://github.com/orgs/galacean/people/johanzhu) [#107](https://github.com/galacean/engine-spine/issues/107)
- [ ] ~~🟢 spine 性能优化（ 30% 以上）、结构优化和代码整洁度 [#105](https://github.com/galacean/engine-spine/issues/105)~~



### 动画/物理小组

负责人： [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)

#### 物理

- [x] 🔴 物理功能强化 [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)
- [ ] 🔴 Joint功能接入编辑器（Spring, Hinge, Chain） [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)
- [ ] 🔴 编辑器支持物理材质  [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)
- [ ] 🟡 ~~编辑器包围盒编辑优化  [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)~~
- [x] 🔴 存量问题修复，单测补全及全量功能回归测试  [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)

#### 动画

- [ ] 🟡 ~~Weighted Tangent 支持~~  [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)
- [ ] 🔴 AnimationClip 支持引用切换后的属性更新  [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)
- [x] 🔴 状态机能力优化增强 [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)

     1. AnimatorStateTransition add hasExitTime[2359](https://github.com/galacean/engine/pull/2359)

     2. Support trigger type AnimatorControllerParameter[2374](https://github.com/galacean/engine/pull/2374)

     3. AnimatorStateTransition support fixedDuration[2377](https://github.com/galacean/engine/pull/2377)

- [ ] 🟢 动画物理结合调研  [@luzhuang](https://github.com/orgs/galacean/people/luzhuang)



### XR

- [ ] 🔴 编辑器 XR 配置优化 [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- [ ] 🟡 XR 能力增强，适配更多特性，适配更多后端 [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- [ ] 🟡 推动集团 XR 基建，提升 XR 底层规范与稳定性，推动支付宝扫一扫开放 H5 无感跳转 [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)

### 粒子

- [ ] ~~🟢 Limit velocitry Over life [@MrKou47](https://github.com/orgs/galacean/people/MrKou47)~~
- [ ] ~~🟢 Mesh 发射器 [@MrKou47](https://github.com/orgs/galacean/people/MrKou47)~~



### 其它

- [ ] 🔴 Input 功能增强和易用性优化（已提 PR） [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)

- [x] 🟡 背景音（已提 PR）

  

### 横向基建

#### Viewport

负责人：[@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)

- [ ] 🔴 编辑器 Play 播放模式改造 [@gz65555](https://github.com/orgs/galacean/people/gz65555) [@SwayYan](https://github.com/Sway007)
- [ ] 🔴 Grid 渲染问题，被截断 [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- [ ] 🔴 Gizmo 旋转切面模式 bug 修复  [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- [ ] 🔴 viewport 操作手感优化 [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- [ ] 🔴 UI 组件批量对齐和分布 [#2874](https://github.com/galacean/editor/issues/2874) [@singlecoder](https://github.com/orgs/galacean/people/singlecoder)
- [ ] 🔴 RectTool 1.4 里程碑先支持基本的操作，位移、缩放和旋转 [#2873](https://github.com/galacean/editor/issues/2873) [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)

#### 模版

- [ ] 🔴 模版工程优化，区分测试，预发，线上环境，做到按环境推进发布  [@MrKou47](https://github.com/orgs/galacean/people/MrKou47)

#### VSCode 插件

- [ ] 🟡 基于 ShaderLab 1.3 编译器提供 ShaderLab 语法报错提示、高亮、智能补全的 VSCode 插件 [@SwayYan](https://github.com/Sway007)
- [ ] 🟡 VSCode 插件实现项目脚本、Shader资产本地编辑、云端同步功能 [@SwayYan](https://github.com/Sway007)

#### 编辑器自动化测试

负责人： [@gz65555](https://github.com/orgs/galacean/people/gz65555) [@jtabibito](https://github.com/orgs/galacean/people/jtabibito)

- [ ] 🔴 项目构建，资产构建，预览流程 e2e  [@gz65555](https://github.com/orgs/galacean/people/gz65555)
- [ ] 🔴 后端单测方案，目标覆盖率 40% [@SwayYan](https://github.com/Sway007)
- [ ] 🔴 UI 单测方案，目标覆盖率 40% [@MrKou47](https://github.com/orgs/galacean/people/MrKou47)
- [ ] 🔴 UI 部分拆出编辑器 [@MrKou47](https://github.com/orgs/galacean/people/MrKou47)

#### 其他

- [ ] 🔴 预览架构升级，使用 esm 和 gravity，提升项目和模板预览效率 [@MrKou47](https://github.com/orgs/galacean/people/MrKou47)

- [ ] 🔴 项目权限管理对外 [@MrKou47](https://github.com/orgs/galacean/people/MrKou47)

### 案例

负责人：[@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)

| 功能                                                         | 执行人                                                       | 是否完成 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | -------- |
| 🔴 2D 功能示例 - SpriteRenderer [#2343](https://github.com/galacean/engine/issues/2343) | [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp)   |          |
| 🔴 2D 功能示例 - SpriteMask [#2343](https://github.com/galacean/engine/issues/2343) | [@singlecoder](https://github.com/singlecoder)               |          |
| 🔴 2D 功能示例 - TextRenderer [#2343](https://github.com/galacean/engine/issues/2343) | [@singlecoder](https://github.com/singlecoder)               |          |
| 🔴 GUI 功能示例 - UIImage、UIButton、UIWidget、UIText [#2344](https://github.com/galacean/engine/issues/2344) | [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp) [@singlecoder](https://github.com/singlecoder) |          |
| 🟡 ~~GUI 功能示例 - UIMask~~                                     | [@singlecoder](https://github.com/singlecoder)               |          |
| 🟡 Spine 功能示例添加动态换肤                                 | [@johanzhu](https://github.com/johanzhu)                     |          |
| 🔴 Spine 教学示例添加动画编排                                 | [@johanzhu](https://github.com/johanzhu)                     |          |
| 🔴 Spine 教学示例添加动画混合                                 | [@johanzhu](https://github.com/johanzhu)                     |          |
| 🔴 Spine 教学示例添加动画IK                                   | [@johanzhu](https://github.com/johanzhu)                     |          |
| 🔴 物理功能实例 - 动态&&静态碰撞器                            | [@luzhuang](https://github.com/orgs/galacean/people/luzhuang) |          |
| 🔴 物理功能实例 - 关节                                        | [@luzhuang](https://github.com/orgs/galacean/people/luzhuang) |          |
| 🟡 物理功能实例 - 角色控制器                                  | [@luzhuang](https://github.com/orgs/galacean/people/luzhuang) |          |
| 🟢 ShaderLab 功能示例                                         | [@SwayYan](https://github.com/Sway007)                       |          |
| 🔴 高级内置材质集合案例                                       | [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)  |          |



| 游戏 Demo                                                         | 执行人                                                       | 是否完成 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | -------- |
| 🔴 蚂蚁20周年 | [@singlecoder](https://github.com/singlecoder) [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp) [@johanzhu](https://github.com/johanzhu) |          |
| 🟡 制作物理小游戏模版                                         | [@luzhuang](https://github.com/orgs/galacean/people/luzhuang) |          |
| 🔴 第三人称角色控制模版                                       | [@luzhuang](https://github.com/orgs/galacean/people/luzhuang) |          |
| 🔴 写实数字人结合 TTSA 案例                                   | [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)  [@zhuxudong](https://github.com/orgs/galacean/people/zhuxudong) |          |
| 🟢 中大型场景渲染                                             | [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)  [@zhuxudong](https://github.com/orgs/galacean/people/zhuxudong) |          |
| ~~🟢 2D 经典游戏复刻 - 角色控制类的游戏，参考：[吸血鬼幸存者](https://play.google.com/store/apps/details?id=com.poncle.vampiresurvivors&hl=zh&pli=1)~~ | [@singlecoder](https://github.com/singlecoder) [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp) [@johanzhu](https://github.com/johanzhu) |          |

### 文档

负责人：[@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)

1.4 里程碑文档改造计划：https://yuque.antfin.com/zhanyingwei.zyw/wer5yn/wicgbxm65fpefntk

1.4 手册目录整理：https://github.com/galacean/engine/issues/2358

|                                                              | 执行人                                                       | 是否完成 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | -------- |
| 🔴 【新增】Script 文档                         | [@MrKou47](https://github.com/MrKou47)                       |          |
| 🔴 【新增】为 XXX 开发者准备的 Galacean 指南                        | @ALL                                                         |          |
| 🔴 【改造】新内容                        | [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp)                            |          |
| 🔴 【改造】了解基础内容                        | @ALL                            |          |
| 🔴 【改造】模型工作流                       | [@zhuxudong](https://github.com/zhuxudong)    |          |
| 🔴 【改造】性能优化                       | [@gz65555](https://github.com/orgs/galacean/people/gz65555)    |          |
| 🔴 【改造】脚本编写                      | [@MrKou47](https://github.com/MrKou47)    |          |
| 🔴 【改造】开发流程                        | @ALL                          |          |
| 🔴 【改造】动画工作流                                  | [@luzhuang](https://github.com/luzhuang)                     |          |
| 🔴 【改造】增加物理与交互| [@luzhuang](https://github.com/luzhuang)[@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp)     |          |
| 🔴 【改造】设计渲染效果| [@zhuxudong](https://github.com/zhuxudong)[@SwayYan](https://github.com/Sway007)[@MrKou47](https://github.com/MrKou47)                    |          |
| 🔴 【改造】开发 XR 项目                                            | [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp)   |        |
| 🔴 【改造】小游戏适配                                       | [@singlecoder](https://github.com/singlecoder)               |          |
| 🔴 【新增】后续新增的功能都遵循新版文档                   | @ALL                                                         |          |

### 埋点

负责人：[@MrKou47](https://github.com/orgs/galacean/people/MrKou47)

现有埋点 https://log.alipay.com/index_v4.htm#/home/common?processViewType=COL&spma=a3352&tabKey=log

|                                                              | 执行人                                                       | 是否完成 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | -------- |
| 🔴 动画                                                       | [@luzhuang](https://github.com/orgs/galacean/people/luzhuang) |          |
| 🟡 物理                                                       | [@luzhuang](https://github.com/orgs/galacean/people/luzhuang) |          |
| 🟡 GUI  组件 - UI Transform、Button、Image 等                 | [@singlecoder](https://github.com/singlecoder) [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp) |          |
| 🟡 2D 基础组件 - Sprite、Text、Mask                           | [@singlecoder](https://github.com/singlecoder)  [@cptbtptpbcptdtptp](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp) |          |
| 🟡 2D Viewport 编辑 - 对齐和布局、RectTool 等                 | [@singlecoder](https://github.com/singlecoder)               |          |
| 🔴 Spine 组件                                                 | [@johanzhu](https://github.com/orgs/galacean/people/johanzhu) |          |
| 🔴 Shader 资产 - 创建、编辑 等 [#2876](https://github.com/galacean/editor/issues/2876) | [@SwayYan](https://github.com/Sway007)                       |          |
| 🔴 [渲染](https://github.com/galacean/editor/issues/2875)     | [@zhuxudong](https://github.com/orgs/galacean/people/zhuxudong) |          |
