# gs-ai/OSINTai

⭐ 57 · Python · 推送 2026-11-11 · [GitHub](https://github.com/gs-ai/OSINTai) · 个人维护

**本地优先的 OSINT 爬虫：抓取网页并做情报分析与报告**

面向 OSINT 专业人员、网络安全研究者与数字调查者的异步网页爬虫与分析工具。抓取 HTML/XHTML 页面后提取邮箱、电话、域名、IP、加密货币地址、社交账号等指标，配合 Ollama 本地模型（可选）做结构化情报抽取、风险标记、实体关联、时间线与假设生成；带 Simhash 去重、情报评分排序、代理轮换、断点续爬与 ACE-T 兼容导出。默认不联系 Ollama，分析层可完全离线运行；robots.txt 不被读取，需自行确认授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 异步多种子爬取，支持限时递归扩展与断点续爬
- 指标挖掘覆盖邮箱/电话/域名/IP/BTC/ETH/社交账号
- 可选 Ollama 模型分析（osint-tuned-v3）与 bge-m3 向量嵌入
- 确定性离线分析：证据标注、实体关联、时间线与 ACE-T 导出

## 适用场景

- 对授权目标站点做递归抓取并提取情报指标
- 多来源数据中做实体关联与候选关系发现
- 生成结构化 JSON/JSONL 与可读情报摘要报告
- 以图数据导入 Neo4j/GraphXR 做情报可视化

## 场景标签

`网页抓取` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L12: **OSINTai** is a cutting-edge, AI-enhanced web crawler engineered for **Open Source Intelligence (OSINT)** professi
> L46: - **LLM Content Analysis**: Nonblocking structured intelligence extraction using Ollama models (`osint-tuned-v3:lat
> L105: - **Ollama** (optional; only used when `--ollama` is passed)

## 星数曲线

```mermaid
xychart-beta
    title "gs-ai/OSINTai 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29"]
    y-axis "stars" 52 --> 58
    line [53, 54, 53, 56, 57, 57]
```

2026-10-27 53 → 2026-11-29 57（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1fd681724a84` · [字段定义](../../DATASET.md)*
