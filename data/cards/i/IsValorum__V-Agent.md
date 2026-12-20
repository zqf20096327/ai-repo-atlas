# IsValorum/V-Agent

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/IsValorum/V-Agent) · [官网](https://isvalorum.github.io/V-Agent/) · 个人维护

**Windows 本地优先 AI 代理客户端：跑本地 GGUF 模型并给其真实工具**

面向 Windows 10/11 x64 的开源桌面 AI 代理，支持四种本地引擎（Strata、Strata Rust、llama.cpp、可选 Project Maya）运行 GGUF 模型，也可连接 OpenAI/Claude/Azure/OpenRouter 等远程 API。为模型提供文件、命令、网页搜索、浏览器、桌面控制等工具，通过四级模式（Chat/Light/Standard/Full）与逐操作审批控制权限，内置提示缓存复用、代理记忆、SKILL.md 技能、定时任务与 MCP 服务器扩展，界面支持 14 种语言，更新带 Ed25519 签名校验且无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种本地 GGUF 引擎与远程 API 均可接入，支持自定义预编译引擎
- 四级代理模式与 Ask/Confirm/Automatic 审批策略，由核心强制执行
- 提示缓存复用：本地引擎固定前缀，Claude/OpenAI 连接带缓存开关与时长选择
- 内置 search/pc/web/computer/admin/memory/skills/hf 八个 MCP 服务器，可自加 stdio 或 HTTP 服务器

## 适用场景

- 在本地 PC 上运行 GGUF 模型进行日常对话与文档问答
- 让代理在受控权限下执行文件、命令、浏览器等实际操作
- 通过 MCP 与技能文件扩展代理能力并复用流程
- 管理定时任务、长期记忆与历史会话检索

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A local-first AI agent for Windows.**
> L54: |**Remote APIs**|OpenAI-compatible, Anthropic Claude, Azure OpenAI, OpenRouter and OpenCode endpoints, with per-con
> L86: |Mode|What the agent can use|

## 星数曲线

```mermaid
xychart-beta
    title "IsValorum/V-Agent 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-20"]
    y-axis "stars" 10 --> 38
    line [12, 14, 20, 21, 23, 24, 25, 26, 28, 30, 32, 34, 35, 36, 36]
```

2026-11-21 12 → 2026-12-20 36（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a95440d25b5c` · [字段定义](../../DATASET.md)*
