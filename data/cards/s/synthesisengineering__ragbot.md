# synthesisengineering/ragbot

⭐ 34 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/synthesisengineering/ragbot) · [官网](https://rajiv.com/blog/2023/05/08/introducing-rbot-a-personalized-ai-assistant-written-by-rbot/) · 个人维护

**面向开发者的工作区感知 RAG 对话运行时，带 agent 循环与 MCP**

Synthesis Engineering 方法的参考实现，定位为对话式人机协作运行时：用户提供自己的工作区（ai-knowledge 仓库），Ragbot 提供聊天、向量检索（pgvector）、三级记忆（向量 RAG+实体图+会话记忆）、SKILL.md 技能运行时、双向 MCP（client 与 server）以及手写状态机的 agent 循环（支持沙箱代码执行与确定性重放）。默认经 LiteLLM 接入多家模型，也支持 direct SDK 后端与本地 Ollama。v3.5 起 Qdrant 代码路径移除，pgvector 为唯一内置向量后端。安装需参考 INSTALL.md 与 CONFIGURE.md。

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

- 双向 MCP：六种原语，可作为 server 暴露工作区给 Claude Code/Cursor 等客户端
- 三级记忆：向量 RAG + 实体图 + 会话记忆，会话间有事实固化步骤
- OpenTelemetry GenAI 语义约定的可观测性，OTLP 导出与 Prometheus 指标
- 四级保密等级的跨工作区综合，检索前执行保密门控并记审计日志

## 适用场景

- 在自己的工作区文档上做带引用的检索问答
- 作为 MCP server 让 Claude Code/Cursor 访问本地工作区
- 需要隔离不同保密级别工作区的多人协作问答
- 用 SKILL.md 技能扩展对话运行时的能力

## 场景标签

`RAG` `聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: Ragbot is the chat-led runtime of Synthesis Engineering — the open methodology for systematic human-AI collaboration
> L13: Ragbot v3.4.0 (May 14, 2026) is the next-major-features release. It moves the project from a polished 2024-paradigm

## 星数曲线

```mermaid
xychart-beta
    title "synthesisengineering/ragbot 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-27 34 → 2026-12-26 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `167706318b84` · [字段定义](../../DATASET.md)*
