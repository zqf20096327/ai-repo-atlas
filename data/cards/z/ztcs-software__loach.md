# ztcs-software/loach

⭐ 12 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ztcs-software/loach) · [官网](https://loach.dev) · 组织维护

**给桌面用户的本地优先 AI 工作区，接 Ollama 与 OpenAI 兼容 API**

基于 Tauri 2 + React 19 的原生桌面 AI 工作区：通过 Ollama 运行本地模型，或连接任意 OpenAI 兼容端点。提供 Agents（可调用子代理）、项目 Spaces、文档库（关键词与可选嵌入检索）、记忆、内置工具调用、MCP 服务器接入、文件夹沙箱读写、代码画布、私密会话等。无遥测、无账号、可离线运行，MIT 许可。提供 Windows/Linux/macOS 预构建包，也可用 Node.js 与 Rust 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型（Ollama）与 OpenAI 兼容端点并排切换
- MCP（Streamable HTTP / stdio）接入与开放 Agent Skills 格式
- 文档库支持 SQLite FTS5 关键词与可选嵌入的混合检索
- 数据存本地 SQLite，API 密钥存入系统凭据管理器

## 适用场景

- 离线环境下用本地模型聊天并管理项目文档
- 为不同工作任务保存 Agent 配置与技能组合
- 通过 MCP 与内置工具让模型调用计算、文件读写等能力

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L3: **A native, local-first AI workspace for desktops**
> L21: Loach is a desktop app for working with language models. It runs local models through Ollama and connects to any Op
> L138: Loach doesn't provide built-in models, so it needs a provider: Ollama or an OpenAI-compatible endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "ztcs-software/loach 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-23", "2027-01-01"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-03 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d1f336f1d8d8` · [字段定义](../../DATASET.md)*
