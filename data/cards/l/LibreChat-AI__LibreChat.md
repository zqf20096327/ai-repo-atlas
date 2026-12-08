# LibreChat-AI/LibreChat

⭐ 47,947 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/LibreChat-AI/LibreChat) · [官网](https://librechat.ai/) · 组织维护 · 中文 README

**自托管 AI 对话平台：统一接入多家模型与 Agent 能力**

LibreChat 是一个开源自托管的 AI 对话平台，在单一界面中统一接入多家模型服务，包括 Anthropic、OpenAI、Azure、Google、AWS Bedrock 及任何 OpenAI 兼容的自定义端点，也兼容 Ollama 等本地运行时。除基础对话外，平台提供无代码 Agent 构建、MCP 工具接入、子 Agent、SKILL.md 技能包、代码解释器沙箱、联网搜索、图像生成、语音输入输出、多用户认证（OAuth2/LDAP）、管理面板与 OpenTelemetry 可观测性。部署支持 Docker 与反向代理，可从单机扩展到水平扩展部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 35,411 位贡献者
- 涨星:近 1 天 **+80**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 统一界面接入多家云端与本地模型及 OpenAI 兼容端点
- 无代码 Agent 构建，支持 MCP 工具、Skills 与子 Agent
- 代码解释器提供多语言沙箱执行（基于 ClickHouse/code-interpreter）
- 多用户认证（OAuth2/LDAP）与浏览器端管理面板

## 适用场景

- 为团队或个人自托管一个聚合多家模型服务的聊天界面
- 构建和分享面向特定任务的自定义 AI Agent
- 在需要多用户与权限管理的组织内部署 AI 对话平台
- 通过 MCP 接入自有工具与数据源进行文件对话

## 场景标签

`聊天机器人` `AI 助手` `多智能体` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L171: LibreChat is a self-hosted AI chat platform that unifies all major AI providers in a single, privacy-focused inter
> L62:  - Anthropic (Claude), AWS Bedrock, OpenAI, Azure OpenAI, Google, Vertex AI, OpenAI Responses API (incl. Azure)

## 星数曲线

```mermaid
xychart-beta
    title "LibreChat-AI/LibreChat 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 46752 --> 48001
    line [46856, 46943, 47000, 47059, 47105, 47128, 47150, 47200, 47264, 47326, 47350, 47369, 47393, 47419, 47458, 47526, 47563, 47588, 47624, 47647, 47709, 47758, 47798, 47840, 47865, 47897, 47897]
```

2026-11-08 46,856 → 2026-12-08 47,897（+1,041）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bdaab29dff19` · [字段定义](../../DATASET.md)*
