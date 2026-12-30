# mttydev/miao

⭐ 544 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mttydev/miao) · [官网](https://mtty.dev/miao) · 个人维护 · 中文 README

**面向开发者的 Rust 开源 AI agent 与多端工作区生态**

由四个组件构成的 Rust 生态：终端 CLI/TUI 版 AI agent（miao）、GPU 渲染终端（mtty）、桌面三栏编码工作室（MiaoDesktop，Tauri 2）与移动端远程控制/移动 AI 工具箱（Miao Remote，iOS/Android）。核心机制包括多供应商模型接入与会话中切换、V2 durable prompt admission（工作中追加需求或排队）、子 agent 协作与会话恢复/导出、每轮 token/成本遥测、MCP/LSP 支持。桌面与移动端提供安装包；云端同步等功能 Beta 期免费，后续将转入可选付费层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Rust 独立二进制，运行无需 Node.js/Bun
- 接入 OpenAI/Anthropic/DeepSeek 及自定义 OpenAI 兼容端点，可会话中切换模型
- V2 durable prompt admission：任务运行中追加需求或排队后续输入
- 子 agent 协作、会话恢复/分叉/导出，以及每轮 token 与成本遥测

## 适用场景

- 在终端中运行多模型编码 agent 并控制上下文与成本
- 通过桌面三栏界面审阅 diff、审批工具调用并管理多工作区任务
- 用手机远程接管电脑终端和 AI CLI 会话
- 多个 CLI agent（miao/claude/codex/gemini 等）并排运行并跟踪各自状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **miao is an open-source Rust AI agent and full-stack workspace ecosystem** spanning the terminal (**miao**), an AI
> L23: |**miao**|Open-source AI agent (CLI & TUI)|Rust (macOS, Linux, Windows) — zero Node/Bun runtime|Fast terminal codin
> L31: - **Model freedom without vendor lock-in**: Connect OpenAI, Anthropic, DeepSeek, Command Code, or custom OpenAI-com

## 星数曲线

```mermaid
xychart-beta
    title "mttydev/miao 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 97 --> 584
    line [137, 180, 232, 275, 333, 393, 414, 458, 487, 497, 508, 517, 523, 514, 515, 519, 528, 534, 535, 537, 538, 539, 540, 543, 544, 544]
```

2026-12-01 137 → 2026-12-30 544（+407）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6cd30f803e23` · [字段定义](../../DATASET.md)*
