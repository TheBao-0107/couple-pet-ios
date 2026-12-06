# couple-pet-ios

一款面向异地恋情侣的原生 iOS 异步养宠 App（规划与设计规范阶段）。

> 不需要双方同时在线——你忙里偷闲来喂一次宠物、放一颗玩具、留一张便签；TA 稍后打开 App 看到小碗里温热的食物，就能感受到跨越距离的暖意。

## 当前仓库内容

目前仓库保存了项目的设计宪章与面向 AI Coding Agent 的 Apple-Grade SwiftUI 开发技能包，方便在 Mac + Xcode 开始原生开发时直接作为长期审美与工程约束：

- `DESIGN.md` — 产品视觉气质（「暖光柔矢量 × 苹果液态玻璃外壳」）、昼夜光影色板、排版圆角、动效与触觉规范及反 AI 廉价感清单。
- `.agents/skills/apple-couple-pet-ui/SKILL.md` — 专属 iOS Design Engineer Agent Skill（兼容 Antigravity、Claude Code、Cursor 等）。
  - `references/hig-and-swiftui-craft.md` — 现代 SwiftUI API 规范、Liquid Glass 向下兼容封装、弹簧动效 tokens、`CoreHaptics` 心跳/呼噜/投喂触觉引擎代码。
  - `references/emotional-pet-ux.md` — 异步爱意痕迹设计矩阵、Rive 宠物状态机契约、反焦虑微文案与 WidgetKit/灵动岛规范。

## 技术方向（规划中）

- **平台**：iOS 原生（Swift / SwiftUI / Xcode on macOS）
- **核心能力**：Rive 状态机动画、CoreHaptics 情感触觉、WidgetKit 交互小组件、ActivityKit 灵动岛、异步双人数据同步（CloudKit / Supabase 待定）
