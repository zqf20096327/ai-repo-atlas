# craftlab-ai/skycraft

⭐ 3 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/craftlab-ai/skycraft) · [官网](https://github.com/craftlab-ai/skycraft) · 个人维护

**Windows 桌面 AI 助手（早期开发中）**

以 Rust 编写的 Windows 桌面助手项目，依据书面产品规格（docs/product-spec.md）从零实现，非沿用其他应用源码。当前处于早期阶段，仅为 UI 基础：尚不具备截屏、调用模型、控制应用、语音、例程与 MCP 能力，界面会明确提示请求未被执行。构建需安装 Rust MSVC 工具链及对应 target，通过 cargo run 运行。项目规则要求功能须通过测试与 Windows 行为验证后才可声明实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 实现的 Windows 桌面助手，基于书面产品规格 clean-room 重写
- 当前仅含 UI 基础，未实现截屏/模型调用/应用控制/语音/MCP
- 界面明确报告请求在组件实现前不会被执行
- 使用 egui（主题标签）与 Rust MSVC 工具链构建

## 适用场景

- 跟踪 Windows 桌面 AI 助手项目的开发进展
- 在 Windows 上从源码构建并运行当前 UI 基础

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Skycraft is an independent Windows desktop assistant project, being implemented in Rust. It is being built from a wr
> L5: **Status: early clean-room rewrite.** The current app is a UI foundation only: it does not capture the screen, call 

## 星数曲线

```mermaid
xychart-beta
    title "craftlab-ai/skycraft 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `639b9aace20b` · [字段定义](../../DATASET.md)*
