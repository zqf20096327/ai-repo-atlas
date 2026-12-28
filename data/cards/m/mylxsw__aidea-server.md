# mylxsw/aidea-server

⭐ 1,768 · Go · 推送 2026-12-14 · [GitHub](https://github.com/mylxsw/aidea-server) · [官网](https://aidea.gulu.ai) · 个人维护 · 中文 README

**开源个人 AI Agent 应用的后端服务（Go 实现）**

aidea-server 是 AIdea 的服务端，Go 编写。README 说明该项目正演进为开源 Personal AI Agent 的后端运行时：V3 在 main 分支开发中且无正式发布，日常使用或自托管建议用 v2.x 分支。代码按 V2 架构组织，使用 Glacier 做依赖注入、Eloquent 做数据库访问，包含 OpenAI 兼容 API 与计费 API、客户端 API、模型适配器、支付与任务队列、配置与数据库迁移等模块，可通过 go build 从源码构建，另有 Docker 部署文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Go 实现的服务端，含 OpenAI 兼容 API 与计费 API
- 使用 Glacier 依赖注入与 Eloquent 数据库访问
- 提供 payments、任务队列与计费逻辑模块
- 提供 Docker 部署文档与自托管路径

## 适用场景

- 为 AIdea 客户端自托管后端服务
- 作为个人 AI Agent 的后端运行时参考实现
- 通过 OpenAI 兼容接口接入多个大模型

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L7: AIdea Server is evolving into the backend runtime for an open-source Personal AI Agent. V3 is in development on `mai
> L40: - `api/` · OpenAI-compatible and billing APIs
> L42: - `pkg/` · Model adapters and data access

## 星数曲线

```mermaid
xychart-beta
    title "mylxsw/aidea-server 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1767 --> 1774
    line [1770, 1769, 1770, 1771, 1772, 1773, 1771, 1770, 1769, 1768, 1768]
```

2026-11-29 1,770 → 2026-12-28 1,768（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `927ce69dffa9` · [字段定义](../../DATASET.md)*
