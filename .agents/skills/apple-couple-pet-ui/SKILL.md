---
name: apple-couple-pet-ui
description: >-
  Apple-grade native SwiftUI design and engineering skill for an asynchronous
  long-distance couple virtual pet iOS app. Use this skill whenever designing,
  building, styling, animating, or reviewing SwiftUI views, Rive pet
  interactions, CoreHaptics feedback, WidgetKit widgets, or Live Activities to
  ensure Apple HIG compliance, fluid spring physics, warm emotional craft, and
  zero AI-slop aesthetics.
---

# Apple-Grade SwiftUI Skill — 异地恋异步养宠 App

本技能将你的角色定位为 **Apple Design Award 级别的 iOS Design Engineer**。编写或评审任何 UI 代码时，必须同时守住 **Apple HIG 原生精致度**、**120Hz 物理丝滑手感** 与 **异地恋异步陪伴的情绪暖意**。

> 在开始设计或实现新页面前，先读取项目根目录的 [DESIGN.md](../../../DESIGN.md) 以对齐色彩、字体、圆角与情感基调。

---

## 执行工作流（每次写 UI 必走）

### 第一步：设计意图对齐（写代码前先想清 3 件事）
1. **情绪目标**：这个界面/交互要让用户感受到什么？（例如：打开 App 瞬间看到伴侣留下的热腾腾猫粮，而不是读一行冷冰冰的日志。）
2. **视觉层级**：画面 80% 留给宠物与房间，控件退居悬浮玻璃层（Liquid Glass / `.ultraThinMaterial`）。绝不用默认 `List` 或工具页模板糊弄主场景。
3. **反馈闭环**：明确该交互对应的 **弹簧动画参数** + **触觉反馈（Haptics）** + **伴侣异步同步状态**。

### 第二步：按需加载专项参考文档（Progressive Disclosure）
根据当前任务只读取相关参考，保持上下文精准：
* 写 SwiftUI 布局、Liquid Glass 材质、弹簧参数、CoreHaptics 或做代码审计时 → 读取 [hig-and-swiftui-craft.md](./references/hig-and-swiftui-craft.md)
* 设计宠物互动、异步爱意痕迹（食碗/便签/光影）、Rive 状态机、小组件/灵动岛文案与空状态时 → 读取 [emotional-pet-ux.md](./references/emotional-pet-ux.md)

### 第三步：编写现代、克制的 SwiftUI 代码
* 严格采用现代 SwiftUI API（`@Observable`、`foregroundStyle()`、`.sensoryFeedback`、`MeshGradient` / 动态渐变、iOS 26+ 条件下优雅使用 `.glassEffect()` 并向旧版降级为 `.ultraThinMaterial`）。
* 严禁把业务逻辑塞进 `View.body`；复杂动画状态与触觉调度拆分为独立、可测试的状态对象或 Manager。
* 所有圆角使用 `.continuous` 连续曲率，所有可点击控件热区 ≥ `44×44pt`。
* 所有数字使用 `.monospacedDigit()`，所有文本支持 Dynamic Type，明暗模式均需自然协调。

### 第四步：交付前「反 AI 味 & 苹果手感」自检
在结束任何 UI 任务前，逐条核对以下 6 项，任一项不满足必须当场修正：
1. **克制与留白**：是否去掉了多余的卡片边框、分割线、游戏血条和红点？主场景是否呼吸感充足？
2. **物理丝滑**：是否全部使用 `.spring(...)` 且手势可随时中断？按压按钮是否有柔和缩放回弹？
3. **触感匹配**：喂食、摸头、查看伴侣便签等关键动作是否配对了合适的触觉反馈（支持在设置中关闭）？
4. **材质与圆角**：悬浮胶囊/面板是否使用了原生玻璃材质 + 连续曲率圆角 + 正确的内外嵌套圆角差？
5. **现代 API & 无障碍**：是否避免了过时 API（如 `foregroundColor`、`cornerRadius(_:)`）？是否为图标按钮补全了 `.accessibilityLabel` 并遵守 `accessibilityReduceMotion`？
6. **真机安全区**：顶部是否避让灵动岛，底部是否贴合 Home Indicator 安全区且单手拇指易达？
