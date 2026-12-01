# AkashPriyadarshii/jev-curate

⭐ 116 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/AkashPriyadarshii/jev-curate) · [官网](https://jev-curate.vercel.app) · 个人维护

**用 Jev 模型按 rubric 过滤打分 Parquet/JSONL 训练数据集**

Rust/Python 双语言 CLI 与库，流式读取 Parquet/JSONL 大数据集，逐行调用 TypeSafe 的 Jev 模型（jev-latest）做 rubric 判定，输出 clean/rejected/errors 三类文件；内置 reasoning-math、anti-sycophancy、code-correctness 预设与自定义 YAML rubric。核心机制是每行单次请求完成全部 rubric 问题（speculative fan-out）、主机侧 secret_scan 与坏行预过滤、令牌桶限速与 --resume 断点续跑。不重写内容、无本地嵌入/向量库。模型判定走 api.typesafe.ai 远程 API，需 API key；--dry-run 可零 API 调用运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每行单 HTTP 请求并发评估全部 rubric 问题（fan-out），输出 Noul/Score/Choice 判定
- 三个预建 YAML rubric 预设，支持自定义 rubric.yaml
- 有界流式通道 + --resume，支持断点续跑与 --format parquet 保留 Arrow schema
- 主机侧 secret_scan 与 sanity 预过滤，--dry-run 零 API 调用

## 适用场景

- 为微调/pretraining 清洗百万级 Parquet/JSONL 样本
- 按数学推理深度或代码质量等 rubric 批量筛掉低质行
- 先 dry-run 本地扫敏感信息与坏行再决定是否调 API

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: High-throughput synthetic & pretraining dataset sifter in Rust and Python, powered by TypeSafe AI's Jev model (`jev-
> L67: - **Single-round-trip rubrics per row**: Evaluates all rubric questions concurrently in one HTTP request per row vi
> L155: |Jev `Choice` / `Score` / `Noul` judgments|TypeSafe System One (`api.typesafe.ai`)|~$4.20 per 100M tokens ($0.042/

## 星数曲线

```mermaid
xychart-beta
    title "AkashPriyadarshii/jev-curate 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-01"]
    y-axis "stars" 107 --> 117
    line [108, 110, 111, 112, 114, 115, 116, 116]
```

2026-11-08 108 → 2026-12-01 116（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3883cde40d10` · [字段定义](../../DATASET.md)*
