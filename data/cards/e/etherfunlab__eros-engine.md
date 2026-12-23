# etherfunlab/eros-engine

⭐ 81 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**面向 AI 陪伴产品的 Rust 有状态引擎：记忆、关系与角色一致性**

以 Rust 编写的 AI 陪伴引擎，拆分为 core/store/llm 三个库 crate 和一个 HTTP 服务器 crate。围绕陪伴场景提供双层记忆（事实层与关系叙事层）、六维好感度演化、生成前决策的角色决策引擎（规则或可选 LLM judge）、结构化用户画像、SSE 聊天与语音打断通路、群聊（1 用户+7 角色）、约会与世界模拟。OpenRouter 为默认模型通道，可配置 OpenAI 兼容 provider 与 BYOK。要求 Postgres 16+ 与 pgvector；官方 Web 客户端闭源，需自备 UI。AGPL-3.0 许可，商业授权需联系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双层记忆与周年回访机制，跨会话记住用户
- 六维好感度模型：分级写入、时间衰减，可影响是否回复
- 完整聊天与语音通路：SSE 流式、barge-in、BYOK/BYOC
- 群聊导演调度、约会事件与可选世界模拟（默认关闭零查询）

## 适用场景

- 为陪伴类产品提供带持久记忆的角色聊天后端
- 构建日记、教练、辅导等需要长期了解同一用户的角色应用
- 通过 BYOK 让终端用户使用自己的模型端点运行角色对话

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source Rust engine for AI companions that feel real: persistent memory, an evolving relationship model, an
> L22: - 🎭 **Persona Decision Engine (PDE)** — before generation, the engine chooses an action and inner state. Rules work
> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 77 --> 82
    line [79, 78, 79, 80, 81, 81]
```

2026-11-24 79 → 2026-12-23 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6ab454dc8d9b` · [字段定义](../../DATASET.md)*
