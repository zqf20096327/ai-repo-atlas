# Vbj1808/Dokis

⭐ 38 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Vbj1808/Dokis) · [官网](https://vbj1808.github.io/Dokis/) · 个人维护

**RAG 回答的运行时来源审计库：核验每条回答是否有出处**

嵌入在检索与回答交付之间的中间件：从 LLM 回答中抽取事实声明，默认用 BM25 词法匹配映射到检索片段与来源 URL，输出合规率、违规清单与新鲜度判定（fresh/stale/unsupported）；检索前按来源域名白名单过滤片段。默认路径无需 LLM 调用与 API key，输出确定性可复现。以 Python 库形式提供，另带 CLI 信任报告、异步接口及 LangChain/LlamaIndex 适配包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- claim→chunk→URL 的溯源映射与合规率计算
- 默认 BM25 路径无需 LLM 调用与 API key，输出确定性
- 来源白名单过滤与新鲜度策略（supported_fresh/stale/unsupported 判定）
- 提供 LangChain / LlamaIndex 适配包与 CLI 工具

## 适用场景

- RAG 系统上线后拦截无来源或编造的回答
- 企业问答系统按来源白名单做合规审计
- 核验回答所依赖资料的时效性

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: Dokis sits inline between retrieval and response delivery and returns a runtime trust report for the exact answer y
> L35: No LLM call or API key is required for the default BM25 path. Output is deterministic for identical inputs and conf

## 星数曲线

```mermaid
xychart-beta
    title "Vbj1808/Dokis 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-12-03 36 → 2027-01-01 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `27da1c0f0e07` · [字段定义](../../DATASET.md)*
