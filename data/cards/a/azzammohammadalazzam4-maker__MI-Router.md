# azzammohammadalazzam4-maker/MI-Router

⭐ 6 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/azzammohammadalazzam4-maker/MI-Router) · 个人维护

**本地 AI 模型路由网关：按策略在多个模型间分发请求**

部署在应用与 AI 提供商之间的本地网关（默认 127.0.0.1:8787）：接收 OpenAI 风格请求（model="mi-auto"），以确定性分类器选择满足上下文、模态、工具与预算约束的模型，向真实提供商执行调用，并记录 token、延迟、成本、错误与回退。支持 cost/quality/balanced/speed/local_first/custom 六种路由策略、规则优先级、回退链与熔断器、按项目预算（超限返回 HTTP 402），并提供控制面 API、仪表盘与路由解释命令。SQLite 存储，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点 /v1/chat/completions，支持流式
- 六种路由策略与规则优先级，路由元数据附带 mi_router 字段
- 回退链、熔断器与按项目日/月预算控制
- 仪表盘展示路由分布、成本对比与逐模型表现

## 适用场景

- 在本地统一入口接入多个 AI 提供商并按任务路由
- 按项目设置预算上限控制 API 开支
- 用 explain 命令在不花钱的情况下查看路由决策

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: MI-Router sits between your application and AI model providers. It classifies each request,
> L129: OpenAI surface: `GET /v1/models`, `GET /v1/models/{id}`, `POST /v1/chat/completions`

## 星数曲线

```mermaid
xychart-beta
    title "azzammohammadalazzam4-maker/MI-Router 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-11 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `dc28b19eceff` · [字段定义](../../DATASET.md)*
