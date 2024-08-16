Welcome to v1.4 development! 

## Engine

**PM:** [@罐子](https://github.com/orgs/galacean/people/hhhhkrx)

<span style="font-size: 12px;">🔴 高优先级 🟡 中优先级 🟢 低优先级		 ⬜️:Todo  ✅:Done</span>

### 渲染小组

负责人： [@慎思](https://github.com/orgs/galacean/people/zhuxudong)

#### Shader

**关键链路**

-  ⬜️ 🔴 `#include` 的引擎内置 Shader 代码段在编辑器 [可视化](https://github.com/galacean/editor/issues/2665)；  [@睿祺](https://github.com/Sway007)
-  ⬜️ 🔴 ShaderLab 优化解析库优化，包括性能、结构和代码整洁度等； [@睿祺](https://github.com/Sway007)
-  ⬜️ 🔴 引擎所有内置 Shader 迁移到 ShaderLab 版本；[@睿祺](https://github.com/Sway007)

**体验提升**

-  ⬜️ 🔴 Shader Custom UI，新增自定义 Shader UI 的机制（并支持 Hover Info 和双语）； [@睿祺](https://github.com/Sway007)
-  ⬜️ 🟡 Shader 名字分类； [@睿祺](https://github.com/Sway007)
-  ⬜️ 🟡 优化[渲染状态切换问题](https://github.com/galacean/engine/issues/2225)； [@睿祺](https://github.com/Sway007)
-  ⬜️ 🔴 Shader 报错[提示优化](https://github.com/galacean/engine/issues/2248)； [@睿祺](https://github.com/Sway007)

**功能增强**

- ⬜️ 🔴 薄膜干涉**转为内置，并支持相应的 [glTF 插](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_iridescence)；[@罐子](https://github.com/orgs/galacean/people/hhhhkrx)
- ⬜️ 🔴 PBR  Shader 新增 Sheen 效果； [@罐子](https://github.com/orgs/galacean/people/hhhhkrx)
- ⬜️ 🟡 PBR  新增 Volume 效果； [@罐子](https://github.com/orgs/galacean/people/hhhhkrx)
- ⬜️ 🟡 重构 Specular 算法，并支持相应 [glTF 插件](https://github.com/KhronosGroup/glTF/tree/main/extensions/2.0/Khronos/KHR_materials_specular)； [@罐子](https://github.com/orgs/galacean/people/hhhhkrx)

#### Post-processing

- ⬜️ 🔴 高优先级后处理框架开放； [@慎思](https://github.com/orgs/galacean/people/zhuxudong)
- ⬜️ 🔴 FXAA ； [@罐子](https://github.com/orgs/galacean/people/hhhhkrx)

### 2D 小组

- 文本支持字符间的间距 [@诚空](
- Font Atlas 支持动态扩纹理尺寸 [@诚空](
- 使用遮罩不修改现有材质的各种属性 [@诚空](
- Mask mask layer 管理问题 [@诚空](

#### GUI

- GUI 基建 - 交互系统  [@阿霑](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- UI 组件 - UIImage [@阿霑](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- UI 组件 - UIText [@诚空](https://github.com/orgs/galacean/people/singlecoder)
- UI 组件 - UIButton  [@阿霑](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)
- UI 组件 - UIMask [@诚空](https://github.com/orgs/galacean/people/singlecoder)
- UI 组件 - UIWidget  [@阿霑](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)

#### Spine

- 完成最终产品化 @木鳐
- 🌟 性能优化提升 30% @木鳐
- 支持预乘模式 @木鳐
- 编辑器上传支持多骨骼对应相同 atlas @木鳐
- 动态换肤 @木鳐
- benchmark @木鳐



### 动画物理小组

负责人： [@陆庄](https://github.com/orgs/galacean/people/zhuxudong)

#### 物理

- ⬜️ 🔴 Joint功能接入编辑器（Spring, Hinge, Chain）

- ⬜️ 🔴 编辑器支持物理材质

- ⬜️ 🔴 编辑器包围盒编辑优化

- ⬜️ 🔴 存量问题修复，单测补全及全量功能回归测试。

- ⬜️ 🔴 制作物理小游戏模版

#### 动画

- ⬜️ 🔴 Weighted Tangent 支持

- ⬜️ 🔴 AnimationClip支持引用切换后的属性更新

- ⬜️ 🔴 状态机能力优化增强（fixedTime, hasExitTime, setTrigger）

- ⬜️ 🔴 《手把手从0到1制作第三人称游戏》系列教学文章

- ⬜️ 🔴 动画物理结合调研

### XR

- ⬜️ 🔴 编辑器 XR 核心功能入口编辑开放 [@阿霑](https://yuque.antfin.com/zhanyingwei.zyw)

### 粒子

- ⬜️ 🔴 Limit velocitry Over life [@行川](https://yuque.antfin.com/koubo.kb)
- ⬜️ 🔴 Mesh 发射器 [@行川](https://yuque.antfin.com/koubo.kb)

### 其它

- 预览架构升级，使用 esm 和 gravity，提升项目和模板预览效率 [@行川](https://yuque.antfin.com/koubo.kb)

- 项目权限管理对外 [@行川](https://yuque.antfin.com/koubo.kb)

- Input 功能增强和易用性优化（已提 PR） [@阿霑](https://github.com/orgs/galacean/people/cptbtptpbcptdtptp)

- 背景音（已提 PR） [@尘沫](https://yuque.antfin.com/chenmo.gl)

  

### 横向基建

#### Viewport

负责人： [@阿霑](https://github.com/cptbtptpbcptdtptp)

- ⬜️ 🔴 编辑器 Play 播放模式改造 [@月木](https://github.com/gz65555)  [@睿祺](https://github.com/Sway007)
- ⬜️ 🔴 Grid 渲染问题，被截断 [@阿霑](https://github.com/cptbtptpbcptdtptp)
- ⬜️ 🔴 Gizmo 旋转切面模式 bug 修复   [@阿霑](https://github.com/cptbtptpbcptdtptp)
- ⬜️ 🔴 UI 组件批量对齐和分布 [@诚空](https://yuque.antfin.com/chengkong.zxx)
- ⬜️ 🔴 RectTool 1.4 里程碑先支持基本的操作，位移、缩放和旋转 [@阿霑](https://yuque.antfin.com/zhanyingwei.zyw)

#### 模版

- 模版工程优化，区分测试，预发，线上环境，做到按环境推进发布；  [@行川](https://github.com/orgs/galacean/people/MrKou47)

#### VSCode 插件

- ⬜️ 🔴 ....；[@睿祺](https://github.com/Sway007)

#### 编辑器自动化测试

负责人： [@月木](https://github.com/orgs/galacean/people/gz65555)  [@时霖](https://github.com/orgs/galacean/people/jtabibito)

- 项目构建，资产构建，预览流程 e2e [@月木](https://yuque.antfin.com/kevin.hs)
- 后端单测方案，目标覆盖率 40% [@睿祺](https://yuque.antfin.com/yanshiwei.ysw)
- UI 单测方案，目标覆盖率 40% [@行川](https://yuque.antfin.com/koubo.kb)
- UI 部分拆出编辑器 [@行川](https://yuque.antfin.com/koubo.kb)



### 案例

**负责人**：[@罐子](https://github.com/orgs/galacean/people/hhhhkrx)

|                                                      | 执行人                                                       | 备注                                       |
| ---------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------ |
| 写实数字人结合 TTSA 案例                             | [@hhhhkrx](https://github.com/orgs/galacean/people/hhhhkrx)  |                                            |
| GUI 模版示例                                         | [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp)   |                                            |
| Spine 新增功能示例                                   | [@johanzhu](https://github.com/johanzhu)                     |                                            |
| 2D 经典游戏示例，结合 Spine + GUI 等做一个经典小游戏 | [@singlecoder](https://github.com/singlecoder), [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp), [@johanzhu](https://github.com/johanzhu) | 超级玛丽 Mini 版、坦克大战、蚂蚁森林选一个 |
| ......                                               |                                                              |                                            |
|                                                      |                                                              |                                            |

### 文档

要重点改造文档形式，目前仍然有非常大的问题。

负责人：[@阿霑](https://yuque.antfin.com/zhanyingwei.zyw)

|                                      | 执行人                                                       |
| ------------------------------------ | ------------------------------------------------------------ |
| 动画文档形式改造                     | [@luzhuang](https://github.com/luzhuang)                     |
| 物理文档形式改造                     | [@luzhuang](https://github.com/luzhuang)                     |
| GUI 文档                             | [@singlecoder](https://github.com/singlecoder) [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp) |
| Spine 新增功能文档                   | [@johanzhu](https://github.com/johanzhu)                     |
| 编辑器中 UI 组件批量对齐和分布的使用 | [@singlecoder](https://github.com/singlecoder)               |
| 编辑器中 Rect Tool 的使用            | [@cptbtptpbcptdtptp](https://github.com/cptbtptpbcptdtptp)   |
| .......                              |                                                              |
|                                      |                                                              |
|                                      |                                                              |



### 埋点

负责人： [@行川](https://github.com/orgs/galacean/people/MrKou47)

|       | 执行人      |
| ----- | ----------- |
| 动画  | @陆庄       |
| 物理  | @陆庄       |
| GUI   | @诚空 @阿詹 |
| Spine | @木鳐       |
|       |             |







## 领域专项

### 数字人

负责人： [@慎思](https://github.com/orgs/galacean/people/zhuxudong)

- 打通灵境平台，并做好多版本兼容； [@慎思](https://yuque.antfin.com/shensi.zxd)
- 探索类似 [Unity Muse](https://unity.com/cn/products/muse) 和 [Spline AI](https://spline.design/ai-generate) 的 AIGC 能力； [@慎思](https://yuque.antfin.com/shensi.zxd)

### 小游戏

负责人： [@诚空](

### XR

负责人： [阿詹]()



## 技术文章

以下内容可在内部发起一轮投票，优先分享同学最有热情的内容，另外根据受众人群也有一些会拿到行业会议分享。

| **标题（临时）**                                             | **分享人**                                        | **场子** RichLab、小阔天空、重庆前端交流会等 |
| ------------------------------------------------------------ | ------------------------------------------------- | -------------------------------------------- |
| 《设计与开发现代化官网》                                     | [@行川](https://yuque.antfin.com/koubo.kb)        |                                              |
| 《前端编译原理实践 - Galacean ShaderLab》                    | [@睿琪](https://yuque.antfin.com/gaomengqi.gmq)   |                                              |
| 《前端快速开发 Galacean XR 应用实践》                        | [@阿霑](https://yuque.antfin.com/zhanyingwei.zyw) |                                              |
| 《Galacean 后处理如何帮助互动业务提升渲染品质》              | [@慎思](https://yuque.antfin.com/shensi.zxd)      |                                              |
| 《如何使用 Shader 开发令人惊叹的数字人与仿真（国宝）效果》   | [@罐子](https://yuque.antfin.com/guanzi.zy)       |                                              |
| 《如何使用 Galacean 动画系统实现丰富的数字人动画》- 结合最新的动画 Demo | [@陆庄](https://yuque.antfin.com/wz84888)         |                                              |
| 《前端如何使用 Galacean 快速搭建 UI 提效》                   | [@诚空](https://yuque.antfin.com/chengkong.zxx)   |                                              |
| 《如何使用 Galacean 快速开发一个营销特效》                   |                                                   |                                              |
| 《如何使用 Galacean Spine 在前端实现生动的 2D 动画 》        | [@木鳐](https://yuque.antfin.com/zhubei.zb)       |                                              |
| 《Galacean Web IDE 产品设计与架构》                          | [@月木](https://yuque.antfin.com/kevin.hs)        |                                              |

## 会议交流

| **标题**                      | 编写人                                                       |      |
| ----------------------------- | ------------------------------------------------------------ | ---- |
| 《Unite 2024 参会总结》       | [@诚空](https://yuque.antfin.com/chengkong.zxx) [@烧鹅](https://yuque.antfin.com/qianwei.xqw) |      |
| 《Unreal 开发者大会交流回顾》 |                                                              |      |
|                               |                                                              |      |

## 视频



