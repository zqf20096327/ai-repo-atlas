# etherfunlab/eros-engine

⭐ 78 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**AI 伴侣产品的 Rust 有状态核心：记忆、关系与人格决策**

以 Rust 编写的开源引擎，面向构建 AI 伴侣类产品的开发者：提供两层持久记忆（用户事实层与关系叙事层）、六个维度的好感度模型、生成前的人格决策引擎（规则开箱即用，可选 LLM judge）以及结构化用户画像。完整聊天路径支持 SSE 流式、图像理解与生成、按任务模型选择与回退；另有可中断的语音通道、群聊、约会与模拟世界等可选系统。以三个 crates.io 库或 Docker 服务形式交付，需 Postgres 16+ 与 pgvector；官方 Web 客户端闭源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两层持久记忆：用户事实、关系弧线、日期化事件与周年回访
- 六维好感度模型：分级衰减写入，影响语气、深度甚至是否回复
- 人格决策引擎：生成前选定动作与内在状态，可选 LLM judge 流式输出
- 多提供商路由：OpenRouter 默认，[providers] 接入 OpenAI 兼容端点，支持 BYOK/BYOC

## 适用场景

- 为自己的 AI 伴侣产品接入记忆与关系状态后端
- 构建需要长期跟踪用户画像与个性化回复的教练/辅导类应用
- 托管多人格群聊、约会等角色互动玩法

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-12-03", "2026-12-07"]
    y-axis "stars" 65 --> 80
    line [66, 77, 78, 79, 78, 78]
```

2026-11-07 66 → 2026-12-07 78（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3d4367cae7ed` · [字段定义](../../DATASET.md)*
