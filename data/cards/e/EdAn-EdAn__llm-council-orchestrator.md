# EdAn-EdAn/llm-council-orchestrator

⭐ 23 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/EdAn-EdAn/llm-council-orchestrator) · 个人维护

**多模型 LLM 三阶段评议编排库：并行分发、盲评排名、主席合成**

从 LLM Council 三阶段多模型评议架构中提取的 Python 接口与 FastAPI schema 包：用户提示经 OpenRouter 并行分发给多个前沿模型，Stage 2 将各回答匿名化为盲标签进行同行评审并聚合排名，Stage 3 由指定 Chairman 模型合成最终回答。提供 CouncilOrchestrator、异步 OpenRouterClient、Pydantic v2 请求/响应模型、SSE 事件类型与 6 个 FastAPI 端点契约，依赖 Python >=3.10 及 fastapi/httpx/pydantic/uvicorn。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段流水线：并行收集回答→匿名化同行评审→主席合成
- 盲评机制：回答匿名化为 Response A/B 标签并聚合平均排名
- asyncio.gather 经 OpenRouter 并行调度多个模型
- 提供 SSE 流式事件与 6 个 FastAPI 端点契约

## 适用场景

- 让多个模型同时回答并交叉评审后给出合成答案
- 构建带阶段级流式反馈的多模型对话服务
- 复用其 FastAPI schema 快速搭建 council 类服务

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: A sanitized, modular Python interface and FastAPI schema package extracted from the **LLM Council** 3-stage multi-mo
> L19: 1. **Stage 1 — First Opinions (`stage1_collect_responses`)**: Dispatches the user prompt concurrently to all `COUNC

## 星数曲线

```mermaid
xychart-beta
    title "EdAn-EdAn/llm-council-orchestrator 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 24
    line [11, 22, 23, 23]
```

2026-12-26 11 → 2026-12-31 23（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e7a03725197b` · [字段定义](../../DATASET.md)*
