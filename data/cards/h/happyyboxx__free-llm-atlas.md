# happyyboxx/free-llm-atlas

⭐ 10 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/happyyboxx/free-llm-atlas) · 个人维护

**免费 LLM API 平台的策展清单：每日自动探测额度与可用性**

一个免费 LLM API 提供方的聚合数据集与工具集：通过 GitHub Actions 每日定时探测 46+ 提供方的可用性、每日请求量、TPM、并发数与上下文长度，输出机器可读的 providers.json，并自动生成 Hermes / LiteLLM / Portkey / Open WebUI 的网关 YAML 配置。提供按免费层级筛选的探测脚本与 Python 读取示例，Git 历史兼作可用性记录。数据来自多个上游清单的聚合与验证，不含 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 每日 06:00 UTC 自动探测全部提供方状态
- 结构化 providers.json 记录 TPM、RPM、并发数等隐藏限制
- 自动生成 Hermes / LiteLLM / Portkey / Open WebUI 网关配置
- 无信用卡免费层单独标记（19 个提供方）

## 适用场景

- 为零成本生产环境挑选免费 LLM API 提供方
- 对比各免费层的 TPM、并发与上下文限制
- 直接复用生成的网关配置接入多个免费提供方

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L26: Every "free LLM API" list is **stale within a week**. Providers change limits, deprecate models, add cards, shut do
> L30: |**Daily auto-probe**|GitHub Actions hits all **48** providers every day at 06:00 UTC|
> L31: |**Structured data**|`providers.json` — machine-readable, not a markdown table|

## 星数曲线

```mermaid
xychart-beta
    title "happyyboxx/free-llm-atlas 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2dba1be3f76a` · [字段定义](../../DATASET.md)*
