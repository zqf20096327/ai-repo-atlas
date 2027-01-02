# honestTai/hsocial

⭐ 13 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/honestTai/hsocial) · [官网](https://hsocial.app) · 个人维护 · 中文 README

**开源 AI Agent 工作台：多设备加密协同运行多个编码 Agent**

基于 Tauri v2 + React 19 的桌面 AI Agent 工作台，在单一 UI 中运行 Claude Code、Codex、Gemini、Kimi Code、Qwen Code 等 7+ 引擎，支持应用内官方登录、跨 Agent 本地共享记忆与机器级共享 MCP 服务器（26 工具 stdio）。设备间通过 Noise IK/IKpsk1 端到端加密组网，可从 iPhone 远程查看进度、审批操作或接管桌面，内置 4K/60fps 硬件远程桌面、本地语音输入与后台桌面应用控制。提供 macOS/Windows 安装包、Linux Docker 节点、CLI 与插件 SDK；AGPL-3.0 许可，需要 Node.js ^22/24/26。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单桌面 UI 运行 7+ AI 引擎，含应用内官方登录与运行中转向
- 26 工具 stdio MCP 服务器与热加载插件运行时
- Noise IK/IKpsk1 端到端加密多设备组网，自托管零知识中继
- 4K/60fps 硬件远程桌面（macOS ScreenCaptureKit/VideoToolbox，Windows DXGI+H.264）

## 适用场景

- 在多台电脑间协同运行 Claude Code 和 Codex 等编码 Agent
- 从 iPhone 远程查看、审批或接管家里/办公室电脑上的 Agent 任务
- 把 Linux VPS 或 NAS 变成 24/7 私有 Agent 执行节点

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **hsocial is an open-source AI agent workspace for macOS, Windows, and Linux with end-to-end encryption between dev
> L53:  Run Claude Code, Codex, Antigravity, Gemini, Kimi Code, Qwen Code, and OpenCode in one desktop UI with in-app offi
> L137: ### 2. Core CLI & 26-Tool stdio MCP

## 星数曲线

```mermaid
xychart-beta
    title "honestTai/hsocial 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 5, 7, 11, 13, 13]
```

2026-12-26 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `024d53f20760` · [字段定义](../../DATASET.md)*
