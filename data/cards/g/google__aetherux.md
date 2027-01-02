# google/aetherux

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/google/aetherux) · [官网](https://aetherux.dev/) · 组织维护

**面向 agent 开发者的 AI 生成 UI 校验、修复与原生嵌入工具链**

用纯 Rust 编译器处理模型生成的 Jetpack Compose、SwiftUI、React (JSX)、Flutter、A2UI 声明式 UI 子集，无需 Xcode、Gradle、模拟器或浏览器。以 MCP 服务器形式接入 agent 配置，提供六个校验工具：布局测量与 WCAG AA 审计、语法语义检查、零模型 token 的自动修复与样式微调、渲染与脚本交互模拟。也可在后端将生成 UI 编译为数据 IR，经 AetherHost 以原生控件在无 WebView 的能力沙箱中嵌入 Android/iOS/Web/Flutter/React Native。仅针对新增或自包含 UI，不是任意代码的通用编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 服务器提供 6 个校验工具（inspect/validate/fix/fit/render/sim）
- aether_fix 与 aether_fit 不调用模型 token
- 编译 5–38 ms，嵌入后沙箱隔离状态并阻断宿主凭据
- 支持 Compose/SwiftUI/JSX/Flutter/A2UI 五种编写格式编译到同一原生沙箱

## 适用场景

- 让 agent 在 IDE 中校验并像素级拟合生成的界面草图
- 把 LLM 生成的界面以沙箱形式嵌入现有原生应用
- 在 CI 脚本中批量渲染与差异校验 AI 生成的屏幕

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L23: `@aetherux/mcp` works on Jetpack Compose, SwiftUI, React, and Flutter files
> L24: with no Aether runtime required. Add it to your agent's MCP configuration (for
> L38: existing app code or third-party UI libraries. Your agent gets six core

## 星数曲线

```mermaid
xychart-beta
    title "google/aetherux 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 32
    line [12, 14, 15, 17, 18, 24, 29, 31, 31]
```

2026-12-21 12 → 2027-01-02 31（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2dda5f2fe6b5` · [字段定义](../../DATASET.md)*
