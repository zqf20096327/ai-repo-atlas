# OskarGroth/ZeroKit

⭐ 325 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**为 Apple 平台提供直接渲染到 Metal 的 UI 组件栈**

ZeroKit 是一套 macOS/iOS 的 Direct-to-Metal UI 库：在单个 NSView/UIView 中渲染界面，不保留视图树，同时接入 IME、VoiceOver、菜单、文件面板等原生系统服务。采用 copy-and-own 分发方式——ZeroKitCore 提供 Swift+Metal 基底，视觉原子与蓝图可直接复制进应用；配套 zerokit CLI（init/add/verify 等）、123 项自动化 GPU/AX/IME 测试，并提供 --agent-inspect 与 zerokit-mcp.py 使编码代理可核验自身改动。通过 SwiftPM 引用，MIT 许可，提供公证的 macOS 展示应用与 iOS TestFlight。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 NSView/UIView 直渲 Metal，空闲时 0 Hz，无保留视图树
- zerokit CLI 提供脚手架、蓝图安装、headless 自验证等命令
- --agent-inspect 与 Scripts/zerokit-mcp.py 使编码代理可核验 UI 改动
- 含 9 个视觉原子与 20 个 copy-and-own 蓝图（图表、终端、看板等）

## 适用场景

- 为 macOS/iOS 构建完全自绘的 Metal UI
- 让编码代理生成 UI 并通过 zerokit verify 自动验证
- 渲染十万级数据点的 120 Hz 图表或流式列表

## 场景标签

 · 领域:软件开发工具/UI 框架

## 证据(README 行号)

> L17: **ZeroKit = Direct-to-Metal UI for macOS & iOS (`Radix + shadcn/ui for Metal`).**
> L76: |**`ZeroKitTestKit` & `ZeroKitCLI`**|Headless GPU/AX verification & `shadcn`-style CLI|`TestHarness`, executable `C

## 星数曲线

```mermaid
xychart-beta
    title "OskarGroth/ZeroKit 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 74 --> 347
    line [96, 194, 211, 223, 270, 290, 295, 325, 325]
```

2026-12-21 96 → 2026-12-29 325（+229）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6841f9beed57` · [字段定义](../../DATASET.md)*
