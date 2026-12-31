# OshriFatkiev/ollama-cloud-free-tier

⭐ 15 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/OshriFatkiev/ollama-cloud-free-tier) · 个人维护

**Ollama 云端模型免费额度可用性追踪清单**

追踪 Ollama Cloud 各模型在 Free 账户下是否可用的非官方清单仓库。以最小 prompt（要求回复 OK）探测每个云端模型，记录模型名、状态、HTTP 状态码、探测时间与脱敏错误摘要，并将结果以表格形式渲染进 README，历史结果存入 data/history.jsonl。提供 uv 管理的 Python 脚本用于发现候选模型、逐个或批量探测，以及 GitHub Actions 手动触发的工作流。README 警告：自 2026-11-24 起免费层已失效，全部 23 个被测模型返回 HTTP 402。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个 Ollama 云端模型的 Free 账户可用性探测结果表
- 历史探测结果保存于 data/history.jsonl（追溯至 2026 年 5 月）
- 提供 discover/probe/render 三个 uv 管理的 Python 脚本
- GitHub Actions 手动触发工作流，secret 配置 API key

## 适用场景

- 查询某个 Ollama 云端模型当前是否可用免费账户访问
- 回溯历史上哪些模型曾在免费层可用
- 自行运行探测脚本检查最新模型状态

## 场景标签

 · 领域:LLM 生态/模型可用性追踪

## 证据(README 行号)

> L8: Unofficial tracker for Ollama cloud models that worked on the Free Ollama Cloud tier.
> L27: |Model|Free?|
> L55: Each model is tested with a minimal prompt:

## 星数曲线

```mermaid
xychart-beta
    title "OshriFatkiev/ollama-cloud-free-tier 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8915c9013e58` · [字段定义](../../DATASET.md)*
