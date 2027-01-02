# mylxsw/aidea-server

⭐ 1,768 · Go · 推送 2026-12-30 · [GitHub](https://github.com/mylxsw/aidea-server) · [官网](https://aidea.gulu.ai) · 个人维护 · 中文 README

**开源个人 AI Agent 的后端服务运行时（Go）**

AIdea 的服务端仓库，用 Go 实现，当前正演进为开源个人 AI Agent 的后端运行时。V3 处于开发中、尚未正式发布，日常使用与自托管建议使用 v2.x 分支或 2.0.1 冻结快照。服务包含 OpenAI 兼容 API 与计费 API、客户端 API、模型适配器、支付/任务队列/计费逻辑，依赖注入使用 Glacier、数据库访问使用 Eloquent，支持通过 go build 从源码构建。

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

- OpenAI 兼容 API 与计费 API（api/ 目录）
- 模型适配器与数据访问封装（pkg/ 目录）
- 含支付、任务队列与计费逻辑（internal/）
- 使用 Glacier 依赖注入与 Eloquent 数据库访问

## 适用场景

- 自托管 AIdea 服务端为客户端提供模型 API
- 基于源码研究个人 AI Agent 后端架构
- 为客户端提供计费与任务队列能力

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: AIdea Server is evolving into the backend runtime for an open-source Personal AI Agent. V3 is in development on `mai
> L40: - `api/` · OpenAI-compatible and billing APIs
> L42: - `pkg/` · Model adapters and data access

## 星数曲线

```mermaid
xychart-beta
    title "mylxsw/aidea-server 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 1767 --> 1774
    line [1769, 1770, 1771, 1772, 1773, 1771, 1770, 1769, 1768, 1768]
```

2026-12-04 1,769 → 2027-01-02 1,768（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `131a55e2c856` · [字段定义](../../DATASET.md)*
