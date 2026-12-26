# KITEG21/holly-manager

⭐ 6 · Python · 推送 2026-11-22 · [GitHub](https://github.com/KITEG21/holly-manager) · 个人维护

**面向软件外包机构的 AI 项目经理：从客户洽谈交付到工时预测**

以 Docker Compose 编排的全栈应用（React 前端、FastAPI、Celery、PostgreSQL+pgvector、Ollama）：LLM 负责对话、信息抽取与任务拆解，所有评分、工时估算、价格与预测由确定性代码计算。流程覆盖客户资格评分、需求文档生成、议价（超限自动升级人工）、报价 PDF、看板/工时/预测与项目文档问答。每条回复强制引用文档片段，商业数字不来自验证过的报价则拦截。无任何 provider key 时回退本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 只对话不决策：价格、评分、估算由确定性代码计算并校验
- 议价超出配置的商业规则即升级人工，代理不被告知底线
- RAG 文档助手强制引用片段（[C1][C2]），无引用即拦截并重试
- LiteLLM 路由配置 Gemini/Claude/OpenAI/Ollama 回退链

## 适用场景

- 自动接洽潜在客户并生成需求文档与报价
- 把确认的需求转为看板、sprint 与工时预测
- 基于项目文档的带引用问答助手

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: Holly Manager does the work of a project manager across the whole life of a project. It talks to prospective clients
> L9: It is built around one idea: **an LLM should talk, not decide.** The models extract information and break work down;
> L160: |Agents|LiteLLM router with a configurable fallback chain: Gemini, Claude (Anthropic), Codex/GPT (OpenAI) and a lo

## 星数曲线

```mermaid
xychart-beta
    title "KITEG21/holly-manager 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-26"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-14 5 → 2026-12-26 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `9aa3bb2e8ce9` · [字段定义](../../DATASET.md)*
