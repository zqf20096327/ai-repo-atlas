# mylxsw/aidea-server

⭐ 1,770 · Go · 推送 2026-12-06 · [GitHub](https://github.com/mylxsw/aidea-server) · [官网](https://aidea.gulu.ai) · 个人维护 · 中文 README

**AIdea 应用的后端服务：接入多款大模型与文生图**

AIdea 的服务端，以 Go 实现，为客户端提供 AI 能力后端：包含 OpenAI 兼容 API 与计费 API、客户端 API、模型适配层、支付/任务队列/计费逻辑、配置与数据库迁移。当前仓库正演进为开源 Personal AI Agent 的后端运行时（V3，开发中未发布），日常使用与自托管建议使用 v2.x 分支。使用 Glacier 做依赖注入、Eloquent 访问数据库，提供 go build 编译命令，另有 Docker 部署文档入口。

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

- OpenAI 兼容 API 与计费 API 服务端
- pkg/ 内模型适配层，支持多模型接入
- 内含支付、任务队列与计费逻辑
- V2 冻结快照（2.0.1）可用于日常使用与自托管

## 适用场景

- 自托管 AIdea V2 后端为客户端提供模型与文生图服务
- 基于 V3 分支跟踪 Personal AI Agent 运行时的开发
- 参考 Go 服务架构（依赖注入、数据库迁移、计费）做代码研读

## 场景标签

`图像生成` `聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: V3 aims to support Claude, GPT, Gemini, Grok, DeepSeek, Qwen, Kimi, GLM, Doubao, and MiniMax, with access through O
> L40: - `api/` · OpenAI-compatible and billing APIs
> L42: - `pkg/` · Model adapters and data access

## 星数曲线

```mermaid
xychart-beta
    title "mylxsw/aidea-server 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-30", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1764 --> 1772
    line [1765, 1770, 1771, 1770, 1769, 1770, 1770]
```

2026-11-07 1,765 → 2026-12-07 1,770（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `88f795e5fb8e` · [字段定义](../../DATASET.md)*
