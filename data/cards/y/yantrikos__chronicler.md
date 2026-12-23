# yantrikos/chronicler

⭐ 22 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yantrikos/chronicler) · [官网](https://github.com/yantrikos/chronicler) · 个人维护

**自托管 AI 角色扮演客户端，本地持久记忆与隐私 ACL**

通过 docker compose 在本机运行的 AI 角色扮演/角色聊天应用：导入 chub.ai 兼容的 v2/v3 角色卡，连接任意 OpenAI 兼容 LLM 端点。核心是 YantrikDB 认知记忆引擎，按 reflex/heuristic/canon 三层写入契约管理记忆，群聊中每条记忆带 visible_to ACL 由检索层过滤。提供 prompt inspector、原生 MCP（tools/resources/prompts）与 npm 扩展 SDK。面向想要跨会话记忆、本地离线运行的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层写入契约：reflex/heuristic/canon 记忆分级与晋升机制
- 每条记忆 visible_to ACL，检索层机械过滤群聊隐私
- 原生 MCP 支持（tools/resources/prompts）与 npm 扩展 SDK
- 支持 Ollama、OpenAI、Anthropic、Gemini、OpenRouter、vLLM、llama.cpp 等端点

## 适用场景

- 长期跑团/角色扮演，需要跨会话保留设定记忆
- 本地离线运行角色聊天，数据不出本机
- 多人角色群聊中保持角色不知道未被告知的秘密
- MCP 原生聊天客户端接入自有工具

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Chronicler — self-hosted AI roleplay client with long-term memory
> L9: Chronicler is an open-source, self-hosted **AI roleplay and character-chat app** you run on your own machine with `d
> L83: - **Three-tier write contract.** Every memory is tagged as **reflex** (ephemeral scene state), **heuristic** (infer

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/chronicler 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18 --> 23
    line [20, 19, 20, 21, 22, 22]
```

2026-11-24 20 → 2026-12-23 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `510140208666` · [字段定义](../../DATASET.md)*
