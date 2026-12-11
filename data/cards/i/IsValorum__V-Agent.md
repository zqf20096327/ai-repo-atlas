# IsValorum/V-Agent

⭐ 35 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/IsValorum/V-Agent) · [官网](https://isvalorum.github.io/V-Agent/) · 个人维护

**Windows 本地优先 AI 桌面代理：运行本地模型并赋予真实工具**

面向 Windows 10/11 x64 的桌面 AI 代理应用：通过 Strata、Strata Rust、llama.cpp、Project Maya 四个本地引擎运行 GGUF 模型，或接入 OpenAI/Claude/Azure/OpenRouter 等远程 API。以 Chat/Light/Standard/Full 四级模式提供文件、命令、网页、浏览器、MCP 等工具，访问范围与审批策略由核心强制执行。安装器免管理员权限安装，更新经 Ed25519 签名验证，无遥测、无账号，界面支持 14 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个本地 GGUF 引擎可选，并支持用户自编译引擎可执行文件
- 分级工具模式与逐操作审批（Ask/Confirm changes/Automatic）
- 内置 MCP 服务器：网页搜索、文件/OCR、无头浏览器、HTTP、桌面自动化、Hugging Face
- 从 Hugging Face 浏览下载模型并按显存/内存量化匹配校验 SHA-256

## 适用场景

- 在个人电脑上用本地 GGUF 模型做带文件与命令工具的代理任务
- 以逐操作审批方式让代理安全地操作本机文件与控制台
- 浏览并下载 Hugging Face 模型，导入已有的 GGUF 文件
- 接入 OpenAI/Claude 等远程 API 使用代理功能

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A local-first AI agent for Windows.**
> L66: |Mode|What the agent can use|
> L68: |**Chat**|Conversation with optional web search and page reading (the globe button). No files, commands or other to

## 星数曲线

```mermaid
xychart-beta
    title "IsValorum/V-Agent 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 37
    line [7, 8, 9, 10, 12, 14, 20, 21, 23, 24, 25, 26, 28, 30, 32, 34, 35, 35]
```

2026-11-13 7 → 2026-12-11 35（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `eb8d68f6da26` · [字段定义](../../DATASET.md)*
