# etherfunlab/eros-engine

⭐ 79 · Rust · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**AI 陪伴应用的 Rust 有状态核心：记忆、关系与人格引擎**

为需要长期陪伴关系的产品提供后端引擎：双层记忆（稳定事实+关系故事/日志/纪念日）、六维好感度随交互增减与时间衰减、人格决策引擎（规则内置，可选 LLM judge）、结构化用户画像与可擦除导出。覆盖完整聊天路径（SSE 流式、图像理解/生成、按任务选模型、回退与审计）、可打断的语音回合、模拟世界、约会与最多七人格群聊。以三个 crates.io 库加 Docker 化 HTTP 服务提供，需自备 Postgres 16+ 与 OpenRouter key；官方 Web 客户端闭源，需自带 UI。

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

- 双层持久记忆与六维好感度模型（带衰减与 ghost 沉默机制）
- 完整聊天路径：SSE 流式、图像请求、按任务模型选择与回退
- 独立语音回合通道，支持 barge-in 与掉线重生成
- BYOK/BYOC：终端用户可自带聊天端点与密钥，角色卡可不经引擎存储

## 适用场景

- 为 AI 陪伴产品提供有状态后端
- 构建需要长期记忆与关系演进的日记/教练/导师类应用
- 自建带群聊、语音和模拟世界的角色聊天服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 77 --> 80
    line [78, 79, 78, 79, 79]
```

2026-11-13 78 → 2026-12-12 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8f03e076e9ea` · [字段定义](../../DATASET.md)*
