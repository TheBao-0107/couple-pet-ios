# Apple HIG & SwiftUI Craft Reference

本参考文档为 `apple-couple-pet-ui` 技能提供可直接落地的 SwiftUI 代码规范、材质降级方案、弹簧预设与 CoreHaptics 模式。

---

## 1. 现代 SwiftUI 必用替换表（杜绝过时 API）

| ❌ 禁止使用的旧写法 | ✅ 必须使用的现代写法 |
| :--- | :--- |
| `.foregroundColor(.red)` | `.foregroundStyle(.red)` |
| `.cornerRadius(20)` | `.clipShape(.rect(cornerRadius: 20, style: .continuous))` |
| `ObservableObject` + `@StateObject` | `@Observable` + `@State`（iOS 17+，RiveViewModel 等第三方兼容类除外） |
| `.animation(.easeInOut(duration: 0.3))` | `.animation(.spring(response: 0.35, dampingFraction: 0.78), value: state)` |
| 手写全屏 `ZStack` 黑色半透明假弹窗 | 原生 `.sheet` + `.presentationDetents` + `.presentationBackground(.ultraThinMaterial)` |
| `NavigationView` | `NavigationStack` |
| `GeometryReader` 滥用做普通对齐 | `containerRelativeFrame`、`visualEffect` 或原生 `Layout` |
| `UIScreen.main.bounds` | 环境变量 / `containerRelativeFrame` / `GeometryProxy` |

---

## 2. Liquid Glass & 半透明玻璃材质封装（向后兼容）

悬浮控制胶囊（底部投喂/玩耍/留便签栏、顶部伴侣状态条）优先适配苹果最新 Liquid Glass，同时在旧版 iOS 自动回退到细腻的 `.ultraThinMaterial` + 0.5pt 高光描边：

```swift
import SwiftUI

struct FloatingGlassSurfaceModifier: ViewModifier {
    var cornerRadius: CGFloat = 28

    func body(content: Content) -> some View {
        if #available(iOS 26.0, *) {
            content
                .glassEffect(.regular.interactive(), in: .rect(cornerRadius: cornerRadius, style: .continuous))
        } else {
            content
                .background(
                    .ultraThinMaterial,
                    in: RoundedRectangle(cornerRadius: cornerRadius, style: .continuous)
                )
                .overlay(
                    RoundedRectangle(cornerRadius: cornerRadius, style: .continuous)
                        .strokeBorder(.white.opacity(0.32), lineWidth: 0.5)
                )
                .shadow(color: .black.opacity(0.08), radius: 16, y: 8)
        }
    }
}

extension View {
    func floatingGlassSurface(cornerRadius: CGFloat = 28) -> some View {
        modifier(FloatingGlassSurfaceModifier(cornerRadius: cornerRadius))
    }
}
```

> **注意**：绝不要给全屏大背景乱套模糊；玻璃材质只属于**浮在宠物房间之上的控制层与轻提示层**，让内容透出柔和光晕。

---

## 3. 苹果级弹簧动画预设（Spring Tokens）

统一收口到 `AppMotion`，禁止在各个 View 里随意写魔数时长：

```swift
import SwiftUI

enum AppMotion {
    /// 轻触按钮、胶囊切换：干脆利落，几乎无过冲
    static let snappy = Animation.spring(response: 0.28, dampingFraction: 0.76)

    /// 卡片展开、便签弹出、投喂食物抛落：自然柔和
    static let gentle = Animation.spring(response: 0.45, dampingFraction: 0.80)

    /// 宠物开心弹跳、爱心冒出：带一点 Q 弹生命感
    static let playful = Animation.spring(response: 0.50, dampingFraction: 0.58)

    /// 昼夜光影缓慢过渡
    static let ambient = Animation.easeInOut(duration: 1.4)
}
```

### 丝滑按压反馈按钮样式（Tactile Press Style）
```swift
struct TactileButtonStyle: ButtonStyle {
    func makeBody(configuration: Configuration) -> some View {
        configuration.label
            .scaleEffect(configuration.isPressed ? 0.94 : 1.0)
            .opacity(configuration.isPressed ? 0.88 : 1.0)
            .animation(AppMotion.snappy, value: configuration.isPressed)
    }
}
```

### 遵守减弱动态效果（Reduce Motion）
当 `@Environment(\.accessibilityReduceMotion)` 为 `true` 时，将弹性位移替换为平滑淡入淡出（`.opacity`），同时保留触觉和清晰的状态变化。

---

## 4. CoreHaptics 情感触感模式

基础反馈直接使用 SwiftUI 原生 `.sensoryFeedback(.impact(flexibility: .soft), trigger: ...)`；涉及情感高光时刻（撸宠呼噜声、伴侣心跳、投喂颗粒）使用 `CoreHaptics`：

```swift
import CoreHaptics

@MainActor
final class PetHapticEngine {
    static let shared = PetHapticEngine()
    private var engine: CHHapticEngine?

    func prepare() {
        guard CHHapticEngine.capabilitiesForHardware().supportsHaptics else { return }
        do {
            engine = try CHHapticEngine()
            engine?.resetHandler = { [weak self] in
                try? self?.engine?.start()
            }
            try engine?.start()
        } catch {
            engine = nil
        }
    }

    /// 发现伴侣留下的爱意便签 / 爱心时的双拍心跳
    func playHeartbeat() {
        guard let engine else { return }
        let beat1 = CHHapticEvent(
            eventType: .hapticTransient,
            parameters: [
                CHHapticEventParameter(parameterID: .hapticIntensity, value: 0.55),
                CHHapticEventParameter(parameterID: .hapticSharpness, value: 0.25)
            ],
            relativeTime: 0
        )
        let beat2 = CHHapticEvent(
            eventType: .hapticTransient,
            parameters: [
                CHHapticEventParameter(parameterID: .hapticIntensity, value: 0.85),
                CHHapticEventParameter(parameterID: .hapticSharpness, value: 0.30)
            ],
            relativeTime: 0.16
        )
        play(events: [beat1, beat2], on: engine)
    }

    /// 抚摸宠物时的轻柔呼噜（Purr）
    func playPurr() {
        guard let engine else { return }
        let continuous = CHHapticEvent(
            eventType: .hapticContinuous,
            parameters: [
                CHHapticEventParameter(parameterID: .hapticIntensity, value: 0.35),
                CHHapticEventParameter(parameterID: .hapticSharpness, value: 0.15)
            ],
            relativeTime: 0,
            duration: 0.45
        )
        play(events: [continuous], on: engine)
    }

    /// 粮粒落入食碗的清脆微震
    func playFoodDrop(count: Int = 3) {
        guard let engine else { return }
        let events = (0..<count).map { index in
            CHHapticEvent(
                eventType: .hapticTransient,
                parameters: [
                    CHHapticEventParameter(parameterID: .hapticIntensity, value: Float.random(in: 0.35...0.55)),
                    CHHapticEventParameter(parameterID: .hapticSharpness, value: 0.72)
                ],
                relativeTime: Double(index) * 0.08
            )
        }
        play(events: events, on: engine)
    }

    private func play(events: [CHHapticEvent], on engine: CHHapticEngine) {
        do {
            let pattern = try CHHapticPattern(events: events, parameters: [])
            let player = try engine.makePlayer(with: pattern)
            try player.start(atTime: 0)
        } catch {
            // Silently ignore on unsupported hardware or background state
        }
    }
}
```

---

## 5. 间距、圆角与布局检查点

* **主屏单手操作区**：核心互动（喂食、玩耍、留小纸条）放在屏幕底部的悬浮玻璃胶囊栏中，拇指自然覆盖；顶部只保留最轻量的状态信息（宠物名 / 伴侣最近来访的柔和指示）。
* **SF Symbols 对齐**：所有图标优先用 `SF Symbols`，指定 `.symbolRenderingMode(.hierarchical)` 或 `.palette`，并结合 `.symbolEffect(.bounce, value: trigger)` 提供原生微动效。
* **嵌套圆角公式**：外层容器圆角 `R`，内边距 `P`，内层元素圆角 `max(R - P, 8)`。
