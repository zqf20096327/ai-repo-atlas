# MoonlightClarity/BLACKICE

⭐ 21 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/MoonlightClarity/BLACKICE) · [官网](https://moonlightclarity.github.io/BLACKICE/) · 个人维护

**Windows 桌面 AI agent：让各模型经 MCP 操控浏览器/文件/shell**

运行于 64 位 Windows 的开源 AI agent（Apache-2.0），以 MCP 服务器形式向 Gemini、ChatGPT、Claude 等外部助手提供内置 Chromium 浏览器、本地文件与 shell 三类工具；也可脱离外部助手自行驱动（Codex/Claude Code 账号、各家 API key 或本地模型）。支持后台浏览器代理不抢占焦点、带完成标准的过夜长任务，动作记录可查看，指令/技能/工具描述可编辑。README 明确不触碰屏幕、物理鼠标、键盘与已打开的桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 作为 MCP 服务器向 Gemini/ChatGPT/Claude 等客户端提供浏览器、文件、shell 工具
- 内置 Chromium 后台浏览器代理，登录状态与表单内容可在人工接管后交还
- 带完成标准、轮次上限与停止时间的过夜自主目标
- 支持 API key、Codex/Claude Code 账号及本地 llama.cpp/Ollama/LM Studio 模型

## 适用场景

- 让 Gemini/Claude 在我工作时后台操作浏览器完成任务
- 把自己的 Windows PC 作为 MCP 服务器接入外部助手
- 用本地模型在自有机器上跑 agent 长任务

## 场景标签

`浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **BLACKICE is an open-source Windows AI agent. It lets Gemini, ChatGPT, or Claude use your PC's browser, files, and 
> L34: BLACKICE connects to outside assistants over **MCP (Model Context Protocol)**, an open protocol that lets one progr
> L38: - **Bring the model you already use.** Signed-in Codex or Claude Code accounts, API keys for OpenAI, Anthropic, Gem

## 星数曲线

```mermaid
xychart-beta
    title "MoonlightClarity/BLACKICE 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 22
    line [11, 13, 18, 19, 21, 21]
```

2026-12-18 11 → 2027-01-02 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `cdbcf7c21966` · [字段定义](../../DATASET.md)*
