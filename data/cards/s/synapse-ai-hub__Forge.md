# synapse-ai-hub/Forge

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/synapse-ai-hub/Forge) · [官网](https://www.synapseaihub.com.ar) · 组织维护 · 中文 README

**构建、编排并分发 AI agent 应用的开源 Python 框架**

synapseForge 是用于创建、装备、运行和分发自主 AI agent 与多 agent 系统的开源框架。用户以 Markdown/YAML 定义 agent、技能、工具与工作流，框架提供权限引擎、注入防护规则、agent 循环（推理→工具调用→执行）、RAG 记忆（ChromaDB）、多 provider 接入、MCP 工具服务器、定时任务与用量计费面板。一条 CLI 命令脚手架生成 Python+React 全栈应用，可本地运行、以 Docker 部署或打包为含内嵌 Python 的桌面便携包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown/YAML 定义 agent/技能/工具/工作流，CLI 一键脚手架全栈应用
- deny-by-default 权限引擎与 prompt 注入/数据泄露防护规则
- RAG 集合（ChromaDB + Gemini 嵌入）与跨会话持久记忆
- 多 provider 接入：Ollama 本地及多家云厂商，密钥加密存储并实时校验

## 适用场景

- 搭建带会话、权限与知识库的完整 agent 应用而非仅 LLM 调用
- 用 YAML DAG 工作流编排多 agent 与工具的确定性流程
- 将 agent 应用打包为 Docker 容器或桌面便携包分发
- 通过 Telegram 远程控制 agent 与管理定时任务

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L15:  An open-source forge for creating, equipping, running and shipping autonomous AI agents.
> L28: synapseForge is an open-source forge for agentic AI and multi-agent systems. You define agents, skills and workflow
> L34: synapseForge gives you an open-source foundation for complete agent applications, not just LLM calls. One CLI comma

## 星数曲线

```mermaid
xychart-beta
    title "synapse-ai-hub/Forge 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-29"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 14, 15, 15]
```

2026-11-30 11 → 2026-12-29 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `834083f7ec00` · [字段定义](../../DATASET.md)*
