# datalayer/jupyter-ai-agents

⭐ 163 · TypeScript · BSD-3-Clause · 推送 2026-12-28 · [GitHub](https://github.com/datalayer/jupyter-ai-agents) · [官网](https://jupyter-ai-agents.datalayer.tech) · 组织维护

**JupyterLab 的 AI 聊天代理：对话操作 Notebook 并执行代码**

为 JupyterLab 提供聊天面板与 CLI 的 AI 代理工具：基于 Pydantic AI 编排，默认以 Jupyter 服务器扩展启动 Jupyter MCP Server，使代理可读写 Notebook、执行代码、管理文件；另提供 prompt、explain-error、REPL 等 CLI 命令做自动化 Notebook 操作。聊天界面默认使用 Anthropic Claude Sonnet 4.0，CLI 支持多家模型服务商。安装需 pip 并固定 datalayer_pycrdt 版本以绕过 pycrdt 的限制；部分 Datalayer 相关功能为默认关闭的预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聊天界面集成 Jupyter MCP Server 工具：执行代码、编辑 Notebook、管理文件
- CLI 提供 prompt、explain-error、REPL 模式，可自动创建/执行单元格
- 支持多家模型服务商：openai、anthropic、azure-openai、google、bedrock、groq、mistral、cohere
- 基于 Pydantic AI 编排与 Vercel AI Elements 界面组件

## 适用场景

- 在 JupyterLab 中通过对话让 AI 生成并执行 Notebook 代码
- 用 CLI 自动化批量操作 Notebook 单元格
- 让 AI 分析并修复 Notebook 中的报错单元格

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: 🪐 ✨ AI Agents for JupyterLab with 🛠️ MCP tools - Chat interface for intelligent notebook interaction, code executio
> L22: By default, the Jupyter MCP Server is started as a Jupyter server extension, providing access to all Jupyter MCP se
> L298: Jupyter AI Agents empowers **AI** models to **interact** with and **modify Jupyter Notebooks**. The agent is equip

## 星数曲线

```mermaid
xychart-beta
    title "datalayer/jupyter-ai-agents 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 162 --> 164
    line [163, 163]
```

2026-12-02 163 → 2026-12-31 163（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8ee2a23b727e` · [字段定义](../../DATASET.md)*
