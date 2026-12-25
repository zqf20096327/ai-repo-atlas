# Valen-Team/open-skydive

⭐ 706 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**开源跨平台桌面 AI 助手：语音/文本操控桌面并逐步审批**

Electron 桌面应用，按口头或输入的指令在多个应用间查找信息、点击按钮、填写表单。支持离线语音识别（含英语/普通话，可选多语言包）、本地视觉模型（Ollama/LM Studio）或托管模型，提供 Single/Dual 模式、逐步点击审批、Esc 中断与接管机制。提供 macOS/Windows/Linux 安装包、shell/PowerShell/Homebrew 安装脚本，可从源码运行（Node.js 22.12+），并通过 stdio MCP 服务器接入 Claude Code、Codex、Cursor、OpenCode。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线语音识别（英语/普通话，可选孟加拉语/印地语/波兰语等多语言包）
- 本地视觉模型支持（Ollama 或 LM Studio）
- 逐步审批与 Esc 中断/双击退出桌面控制机制
- 零依赖 stdio MCP 服务器接入 Claude Code/Codex/Cursor/OpenCode

## 适用场景

- 口述指令让助手在邮件与表单间复制信息
- 比价后自动填写采购决策表并保存草稿
- 在无网或无 API key 环境用本地命令练习桌面操作
- 通过 MCP 让编码代理读取桌面状态并执行操作

## 场景标签

`GUI 自动化` `AI 助手` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open Skydive is an open-source AI desktop assistant that follows spoken or typed instructions to find information, 
> L111: - **Local vision.** Run a vision model locally in Ollama or LM Studio, choose **Single**, and keep cloud features 
> L158: Connect **Claude Code**, **Codex**, **Cursor** or **OpenCode** via the zero-dependency stdio MCP server (`desktop/

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 9 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 30 --> 767
    line [91, 273, 370, 418, 468, 557, 613, 670, 706]
```

2026-12-17 91 → 2026-12-25 706（+615）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f2596ded8b6a` · [字段定义](../../DATASET.md)*
