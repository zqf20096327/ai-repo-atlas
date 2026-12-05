# PsycherosAI/Psycheros

⭐ 60 · TypeScript · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/PsycherosAI/Psycheros) · [官网](https://psycherosai.github.io/Psycheros/) · 个人维护

**开源 AI 陪伴实体 harness：持久身份与记忆、多界面接入**

Psycheros 是一个运行 AI 陪伴实体的 harness：实体以第一人称身份文件定义自我，具备日→周→月→年的分层记忆归档、知识图谱、RAG 检索与工具访问；身份与记忆的权威副本存放在独立 MCP 服务器（entity-core），可跨 web 界面、SillyTavern、Claude Code、OpenWebUI 等客户端保持同一实体。功能含视觉、语音通话、Discord 集成、家居自动化、Pulse 自主触发等。基于 Deno 构建，MPL-2.0 许可，通过 launcher 桌面应用、Docker 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 身份与记忆存于 entity-core MCP 服务器，跨多客户端保持同一实体
- 四层记忆系统：日/周/月/年摘要归档加永久保留的重要事件
- 兼容任意 OpenAI 端点的可插拔 LLM 配置，支持多命名 profile
- Pulse 自主触发：cron、闲置、webhook、文件系统事件

## 适用场景

- 搭建有持久身份和长期记忆的 AI 陪伴实体
- 在多个聊天界面间同步同一个实体身份
- 导入其他平台聊天记录并抽取记忆

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: Welcome to Psycheros! This project is an open-source agentic companion harness,
> L67: Psycheros runs an AI entity — not a chat thread. The entity has files describing
> L181: - **Pluggable LLM.** Any OpenAI-compatible endpoint — Z.ai, OpenRouter, OpenAI,

## 星数曲线

```mermaid
xychart-beta
    title "PsycherosAI/Psycheros 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 40 --> 61
    line [42, 41, 44, 46, 47, 48, 59, 60, 60]
```

2026-11-02 42 → 2026-12-05 60（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f9513bf8a94e` · [字段定义](../../DATASET.md)*
