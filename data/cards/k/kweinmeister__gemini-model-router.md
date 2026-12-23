# kweinmeister/gemini-model-router

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/kweinmeister/gemini-model-router) · 个人维护

**按语义将查询路由到合适 Gemini 模型的 API 服务**

基于 FastAPI 与 Google GenAI SDK for Vertex AI 构建的查询路由服务：使用 semantic-router 依据查询内容的语义相似度，将其分发到 router.yaml 中定义的 Gemini 模型（复杂推理/均衡/高速低成本三档），路由规则与示例语句集中在单一配置文件。提供 POST /query 与健康检查端点，支持本地 uvicorn 运行或部署到 Cloud Run；README 提示默认部署命令公开可访问，生产环境需自行增加认证，并列出输入校验、模型回退等待实现事项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于语义相似度将查询路由到不同档位的 Gemini 模型
- 路由规则、模型与示例语句集中配置于 router.yaml
- POST /query 多模态查询端点与 /health/router 健康检查
- 支持本地运行与 gcloud 一条命令部署到 Cloud Run

## 适用场景

- 按任务复杂度自动在不同成本档位的 Gemini 模型间分流查询
- 为多模态应用搭建统一的模型入口 API
- 以声明式 router.yaml 集中管理路由规则

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A smart, FastAPI-powered router that dynamically routes your queries to the best Gemini model for the job, using the
> L15: The routing is determined by semantic similarity, as defined in `router.yaml`. The router matches the user's query 

## 星数曲线

```mermaid
xychart-beta
    title "kweinmeister/gemini-model-router 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fbceb6606df9` · [字段定义](../../DATASET.md)*
