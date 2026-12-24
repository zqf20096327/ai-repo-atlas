# LibreChat-AI/LibreChat

⭐ 48,534 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/LibreChat-AI/LibreChat) · [官网](https://librechat.ai/) · 组织维护 · 中文 README

**自托管多模型 AI 聊天平台，统一接入各家模型**

自托管的 AI 聊天平台，将多家模型服务商统一到单一界面，支持自定义 OpenAI 兼容端点。核心机制包括：Agents（无代码构建器、市场、子代理、SKILL.md 技能包）、MCP 工具接入、代码解释器沙箱、网页搜索、多用户认证（OAuth2/LDAP）与管理面板。部署支持 Docker 与 Railway/Sealos 一键部署，UI 提供 30 余种语言，可通过 Redis 水平扩展。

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

- 统一接入 Anthropic/OpenAI/Google/AWS Bedrock 及任意 OpenAI 兼容端点
- Agents 体系：无代码构建器、市场、子代理、SKILL.md 技能与 MCP 支持
- 代码解释器 API：Python/Node.js/Go 等多语言沙箱执行
- 多用户认证（OAuth2/LDAP/Email）、管理面板与 OpenTelemetry 可观测性

## 适用场景

- 为团队或企业自托管统一的 AI 聊天入口
- 搭建多用户、带权限管理的内部 AI 助手平台
- 接入本地模型（Ollama 等）构建隐私可控的聊天环境

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L62:  - Anthropic (Claude), AWS Bedrock, OpenAI, Azure OpenAI, Google, Vertex AI, OpenAI Responses API (incl. Azure)
> L171: LibreChat is a self-hosted AI chat platform that unifies all major AI providers in a single, privacy-focused inter
> L173: Beyond chat, LibreChat provides AI Agents, Model Context Protocol (MCP) support, Artifacts, Code Interpreter, cust

## 星数曲线

```mermaid
xychart-beta
    title "LibreChat-AI/LibreChat 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 47351 --> 48641
    line [47458, 47526, 47563, 47588, 47624, 47647, 47709, 47758, 47798, 47840, 47865, 47897, 47947, 48044, 48092, 48123, 48147, 48185, 48244, 48267, 48324, 48352, 48390, 48407, 48439, 48479, 48534]
```

2026-11-25 47,458 → 2026-12-24 48,534（+1,076）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1f904ae511c1` · [字段定义](../../DATASET.md)*
