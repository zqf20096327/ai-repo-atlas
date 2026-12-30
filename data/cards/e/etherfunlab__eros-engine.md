# etherfunlab/eros-engine

⭐ 81 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 组织维护 · 中文 README

**面向 AI 陪伴产品的 Rust 有状态引擎：记忆/关系/角色一致性**

以 Rust 实现的陪伴类应用状态核心，由 core/store/llm 三个库 crate 与一个 HTTP 服务组成，通过 cargo 或 Docker 分发。提供双层记忆（共享+每角色私有）、六维好感度演化、角色决策引擎、SSE 流式聊天与语音打断通路、群聊、约会与生活事件模拟。要求 Postgres 16+ 与 pgvector，默认经 OpenRouter 调用模型并支持配置 OpenAI 兼容端点。官方 Web 客户端闭源，需自备 UI。许可证为 AGPL-3.0-only，另提供商业授权联系方式。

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

- 双层记忆：共享层+每角色私有层，含纪念日回归的日记
- 六维好感度按分级衰减写入，影响语气、深度与是否回复
- 完整聊天通路：SSE 流式、图像理解、BYOK/BYOC、调用审计
- 支持最多 64 个角色的群聊与导演调度

## 适用场景

- 为陪伴/日记/教练/家教类产品搭建有状态后端
- 需要跨会话记忆与关系演化的角色聊天服务
- 下游服务让终端用户自带模型端点与密钥（BYOK）

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a
> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-30"]
    y-axis "stars" 77 --> 82
    line [79, 78, 79, 80, 81, 81]
```

2026-12-01 79 → 2026-12-30 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fd81017f20f6` · [字段定义](../../DATASET.md)*
