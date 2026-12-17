# jupyterlab/jupyter-ai

⭐ 4,465 · Python · BSD-3-Clause · 推送 2026-12-17 · [GitHub](https://github.com/jupyterlab/jupyter-ai) · [官网](https://jupyter-ai.readthedocs.io/) · 组织维护

**将 AI agent 接入 JupyterLab 计算笔记本的扩展**

Jupyter AI 是 JupyterLab 的开源扩展，提供原生聊天界面，通过 Agent Client Protocol (ACP) 集成多个 AI agent；agent 依赖安装后可被自动检测。内置 Jupyter MCP server，agent 可读写文件、运行终端命令、操作笔记本；权限系统要求用户在写文件或执行命令前审批。支持多并发会话、拖放文件或单元格作为上下文、同服务器多用户实时协作，并可通过 entry points API 注册自定义 AI persona。仓库含 jupyter-ai 与 jupyter-ai-core 两个包，目前处于 JupyterLab 组织孵化阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 ACP 集成 Claude、Gemini、GitHub Copilot 等多类 agent，依赖装好后自动检测
- 内置 Jupyter MCP server，agent 可读写文件、运行终端命令、操作笔记本
- 权限系统：写文件与执行命令前需用户审批
- 支持自定义 MCP server 与通过 entry points API 构建自有 AI persona

## 适用场景

- 在 JupyterLab 中用聊天方式让 coding agent 修改代码与笔记本
- 为 agent 配置领域专属的 MCP 工具与资源
- 团队多人同时连接同一服务器协作开发

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  An open source extension that connects AI agents to computational notebooks in JupyterLab.
> L7: Jupyter AI brings agentic AI to JupyterLab. It provides a native chat UI where you can collaborate with frontier AI 
> L11: Jupyter AI is designed to be flexible and extensible. You can add custom MCP servers to give agents access to domai

## 星数曲线

```mermaid
xychart-beta
    title "jupyterlab/jupyter-ai 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4446 --> 4466
    line [4447, 4448, 4449, 4450, 4451, 4452, 4453, 4455, 4456, 4458, 4459, 4458, 4461, 4462, 4463, 4464, 4463, 4464, 4465, 4465]
```

2026-11-18 4,447 → 2026-12-17 4,465（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ce4734eeb2f2` · [字段定义](../../DATASET.md)*
