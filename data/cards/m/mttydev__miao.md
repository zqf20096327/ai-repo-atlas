# mttydev/miao

⭐ 543 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mttydev/miao) · [官网](https://mtty.dev/miao) · 个人维护 · 中文 README

**面向开发者的多模型 Rust 终端编码 Agent 及桌面/移动生态**

由四个组件构成的开源生态：Rust 编写的 CLI/TUI 编码 Agent（无 Node/Bun 运行时）、GPU 渲染的 AI 原生终端 mtty（多 Agent 面板与 SSH）、Tauri 三栏桌面工作室 MiaoDesktop，以及 iOS/Android 远程控制与移动 AI 工具箱 Miao Remote。核心机制包括会话内切换模型与推理档位、任务中途插话与排队、子代理协作、持久会话历史（恢复/分叉/导出）、每轮 token/成本/缓存遥测、MCP/LSP 接入与可选 bash 沙箱。项目派生自 opencode，已用 Rust 重写引擎与 UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件原生二进制，运行无需 Node.js 或 Bun
- 多提供商接入：OpenAI、Anthropic、DeepSeek 及自定义 OpenAI 兼容/Anthropic 端点，会话内切换模型
- V2 持久提示准入：任务运行中插入需求或排队后续输入
- 每轮 token、TTFT、缓存与成本遥测，Context Epochs 保持缓存前缀可复用

## 适用场景

- 在终端里让 AI 阅读陌生仓库、修改代码并运行检查
- 在同一界面里对比多个模型而不更换工具链
- 通过手机远程接管电脑上的终端与 AI 会话
- 长任务运行中追加约束而不打断当前执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **miao is an open-source Rust AI agent and full-stack workspace ecosystem** spanning the terminal (**miao**), an AI
> L23: |**miao**|Open-source AI agent (CLI & TUI)|Rust (macOS, Linux, Windows) — zero Node/Bun runtime|Fast terminal codin
> L31: - **Model freedom without vendor lock-in**: Connect OpenAI, Anthropic, DeepSeek, Command Code, or custom OpenAI-com

## 星数曲线

```mermaid
xychart-beta
    title "mttydev/miao 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 41 --> 585
    line [86, 98, 128, 137, 180, 232, 275, 333, 393, 414, 458, 487, 497, 508, 517, 523, 514, 515, 519, 528, 534, 535, 537, 538, 539, 540, 540]
```

2026-11-27 86 → 2026-12-26 540（+454）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `635ef37e5072` · [字段定义](../../DATASET.md)*
