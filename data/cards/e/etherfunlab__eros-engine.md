# etherfunlab/eros-engine

⭐ 81 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**给 AI 陪伴产品提供持久记忆与关系状态的 Rust 引擎**

以 Rust 编写、按四个 crate 划分领域逻辑、模型访问、持久化与 HTTP 服务的有状态引擎，供陪伴类产品长期记住同一用户。提供双层记忆（共享层与每角色私有层）、六维好感度演化与衰减、生成前的角色决策引擎（规则加可选 LLM 评审）、完整聊天与低延迟语音回合路径（SSE 流式、打断、逐任务模型选择与回退）、群聊、约会与日程世界模拟。以 crates.io 库或 Docker 镜像形式提供，需自备 Postgres 16+（pgvector）、Supabase JWT 认证源与 OpenRouter API key；官方 Web 客户端闭源，需自带 UI。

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

- 双层记忆与好感度演化：跨会话持久，六维关系状态按分级写入与时间衰减变化
- 角色决策引擎在生成前决定回合走向，可选 LLM 评审并可流式输出推理
- 聊天与语音双通道：SSE 流式、图像理解与生成、打断重生成、异步队列端点
- BYOK/BYOC：终端用户可自带聊天端点与密钥，可服务引擎不存储的角色卡

## 适用场景

- 为 AI 陪伴应用提供跨会话的记忆与关系状态后端
- 构建日记、教练、导师等需要长期了解同一用户的产品
- 给角色聊天产品接入多模型路由与语音打断能力

## 场景标签

`模型网关` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open-source Rust engine for AI companions that feel real: persistent memory, an evolving relationship model, an
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a
> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-27"]
    y-axis "stars" 77 --> 82
    line [79, 78, 79, 80, 81, 81]
```

2026-11-28 79 → 2026-12-27 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f526160e94d1` · [字段定义](../../DATASET.md)*
