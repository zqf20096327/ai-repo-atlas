# Vbj1808/Dokis

⭐ 38 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Vbj1808/Dokis) · [官网](https://vbj1808.github.io/Dokis/) · 个人维护

**RAG 回答的运行时来源审计库：核验每条回答是否有出处**

嵌入在检索与回答交付之间的检查层：从回答中抽取事实声明，映射到检索片段与来源 URL，输出合规率、违规清单与新鲜度判定；检索前按来源白名单过滤片段。默认路径用 BM25 匹配，无需 LLM 调用与 API key，输出确定性可复现。以 Python 库形式提供，另带 CLI 与三个示例工程。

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
- 来源白名单过滤与新鲜度策略（fresh/stale/unsupported 判定）
- 提供 LangChain / LlamaIndex 集成扩展包

## 适用场景

- RAG 系统上线后拦截无来源或编造的回答
- 企业问答系统按来源白名单做合规审计
- 核验回答所依赖资料的时效性

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L22: Dokis sits inline between retrieval and response delivery and returns a runtime trust report for the exact answer y
> L35: **2. Post-generation support auditing.** Extract verifiable factual claims from the response using the default dete

## 星数曲线

```mermaid
xychart-beta
    title "Vbj1808/Dokis 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-12-04 36 → 2027-01-02 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8a70ba576a16` · [字段定义](../../DATASET.md)*
