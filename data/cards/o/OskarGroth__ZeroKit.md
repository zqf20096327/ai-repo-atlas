# OskarGroth/ZeroKit

⭐ 223 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/OskarGroth/ZeroKit) · [官网](https://oskargroth.com/blog/zerokit-metal-ui) · 个人维护

**面向 agentic 时代的 macOS/iOS 直连 Metal UI 引擎与示例**

ZeroKit 是一个直接渲染到 Metal 的 UI 引擎与展示工程：核心 ZeroKitCore 为零依赖的 Swift + Metal 代码，在 1 个 NSView/UIView 内渲染 UI，无保留视图树，空闲时 0 Hz，含 Liquid Glass、文本图集、布局与物理模块，并配 8 个标签页的 Showcase 应用（40 年 UI 时间机器、100 MB Markdown 列表、36.5k 事件日历等）。面向在 coding agent 辅助下开发原生 UI 的开发者：提供 55 项自动化 GPU/AX/IME 测试、无头 Retina 快照与 CLI/MCP 检查器供 agent 自检。明确声明不是 SwiftUI/AppKit/UIKit 的替代框架；README 亦列出 60 Hz 外接显示器下 AppKit 内存更低等边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Metal UI 引擎：零 AppKit/UIKit/SwiftUI 依赖，单 NSView/UIView 渲染，空闲 0 Hz
- 55 项自动化 GPU/AX/IME 测试与 CLI/MCP 检查器（--agent-inspect）支持 agent 构建与验证
- 可复制的 recipe 库（控件、流式转录、Markdown、日历），支持单文件复制进应用
- 同一 ZeroKitCore 无改动编译到 iOS 17+，含 ProMotion、IME、VoiceOver 投影

## 适用场景

- 用 coding agent 从零构建自定义 GPU 渲染的 macOS/iOS 界面
- 为需要 120 Hz、自定义光学与物理效果的 UI 跳出标准框架限制
- 复制单个 recipe 文件为自己的应用添加 Liquid Glass 控件或流式转录列表

## 场景标签

 · 领域:开发者工具/UI 框架

## 证据(README 行号)

> L16: While building Superspace, I started straight with a custom Metal renderer instead of fighting retained view hierar
> L28: ZeroKit is intentionally **not** a drop-in replacement for SwiftUI, AppKit, or UIKit, and it isn't trying to become
> L40: - **Pair it with your coding agent:** Copy `skills/zerokit/` into `~/.claude/skills/`, `~/.gemini/config/skills/`, 

## 星数曲线

```mermaid
xychart-beta
    title "OskarGroth/ZeroKit 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 84 --> 235
    line [96, 194, 211, 223]
```

2026-12-21 96 → 2026-12-24 223（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `95f741f22d06` · [字段定义](../../DATASET.md)*
