# osmandkitay/aura

⭐ 108 · TypeScript · MIT · 推送 2026-10-30 · [GitHub](https://github.com/osmandkitay/aura) · 个人维护

**让网站以声明式清单向 AI agent 开放 HTTP 动作的协议工具链**

AURA 是一个使网页能力可被 AI agent 直接使用的开放协议提案：发布者通过 aura.config.json 声明动作含义、风险、来源与 API 目标，本地编译器从 OpenAPI 3.0/3.1 描述推导自包含 HTTP recipe，发布到静态托管的 .well-known/aura.json；兼容的消费者读取描述符、校验计划并直接调用目标 API。仓库提供 derive/publish/validate 三个 CLI 和参考 runner。协议处于 2.0.0-alpha.3 阶段，无 W3C/IETF 背书；仅支持线性单计划、单 API 源、有限认证方式，不含 planner、模型或托管运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- derive/publish/validate CLI：从 OpenAPI 推导并发布 .well-known/aura.json 描述符
- aura-runner 本地执行已声明的 HTTP 计划并输出结构化结果
- 描述符托管与 API 托管可分离，第三方可为已有 API 发布 recipe
- 发布者声明（publisher/source/aliases/origin）随描述符保留可见

## 适用场景

- 为已有 API 发布可供 agent 消费的机器可读动作描述
- 在本地校验并执行 agent 对站点 API 的调用计划
- 了解面向 agent 的 web 动作声明协议设计

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: AURA makes supported HTTP actions explicit, publishable, and usable through
> L20: The local compiler derives self-contained HTTP recipes; `publish` emits a small
> L22: validates a supplied plan and calls the declared API directly.
> L105: support in agent products are not supplied by the runner.

## 星数曲线

```mermaid
xychart-beta
    title "osmandkitay/aura 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-12-04"]
    y-axis "stars" 105 --> 109
    line [106, 107, 106, 107, 108, 108]
```

2026-11-01 106 → 2026-12-04 108（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `626caf4b6f2f` · [字段定义](../../DATASET.md)*
