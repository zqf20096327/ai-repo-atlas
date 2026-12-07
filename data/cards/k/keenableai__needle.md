# keenableai/needle

⭐ 50 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/keenableai/needle) · [官网](https://keenableai.github.io/needle/) · 组织维护

**给开发者用的网络搜索/检索引擎在线评测基准套件**

Keenable.ai 发布的搜索与检索基准集合，每个基准是查询集加评分方法，统一提供 generate 与 run 两个子命令：前者从公开来源按需生成 gold 查询（RSS、Google Trends、Wikidata、SEC、arXiv、Europe PMC 等），后者对多个搜索/检索引擎统一采样、评分并输出 JSON 报告。覆盖 news（LLM 判分 nDCG@5）、finance（确定性答案召回+可选 LLM 兜底）、scholar、legal、agentic_rare 五个场景，含延迟计时、限速重试与账号/服务错误区分。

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

- 五个基准模块，统一 generate/run CLI 接口，gold 按需生成、仓库不提交
- 多引擎统一评分：snippet 预算统一、限速重试、延迟计时剔除连接预热
- finance 基准使用确定性匹配器（金额带宽数、人名昵称、域名匹配）+可选 LLM 兜底
- 支持数十个引擎，各自通过环境变量配置 API key

## 适用场景

- 横向评测多个网络搜索 API 在时事查询上的排序质量
- 评估引擎对财报数字、注册信息等事实型查询的答案召回
- 比较引擎在全文检索与语义检索（tip-of-the-tongue 查询）上的差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Search and retrieval benchmarks from Keenable.ai. A
> L12: needle <benchmark> run --queries queries.jsonl ...    # evaluate engines on them (JSON report)
> L17: |`news`|fresh, time-sensitive queries from live RSS + Google Trends|LLM relevance judge → nDCG@5|

## 星数曲线

```mermaid
xychart-beta
    title "keenableai/needle 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-07"]
    y-axis "stars" 38 --> 51
    line [39, 40, 41, 43, 46, 48, 49, 50, 49, 50, 50]
```

2026-11-07 39 → 2026-12-07 50（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2000471c2200` · [字段定义](../../DATASET.md)*
