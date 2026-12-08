# AkashPriyadarshii/jev-curate

⭐ 117 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/AkashPriyadarshii/jev-curate) · [官网](https://jev-curate.vercel.app) · 个人维护

**面向 LLM 训练数据筛选的 Parquet/JSONL 数据集过滤 CLI**

以 Rust 流式核心加 Python 绑定实现的数据集筛选工具：逐行读取 Parquet/JSONL，先在本地做 secret_scan 与畸形行预筛（--dry-run 零 API 调用），再调用 TypeSafe Jev 模型按 YAML rubric 打分（Noul 概率、Score 0–4、Choice），单请求并发评估全部问题（speculative fan-out）。输出 clean/rejected/errors/audit/manifest 五类文件，支持 --resume、Parquet schema 保留与限流。评估依赖 api.typesafe.ai 的付费模型端点，本地不含向量库或推理运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单轮 speculative fan-out：一行的全部 rubric 问题在一个 HTTP 请求内并发评估
- 本地 secret_scan 与 sanity 预筛，--dry-run 零 API 调用
- 五路输出：clean/rejected/errors/audit/manifest，fail-closed 评估策略
- 支持 YAML 自定义 rubric、--resume 断点续跑与 Arrow schema 保留

## 适用场景

- 微调前清洗合成数据集与预训练语料
- 按数学推理/代码质量/反谄媚 rubric 过滤训练样本
- 生成逐行评估审计日志与成本估算清单

## 场景标签

 · 领域:LLM 数据工程/数据清洗

## 证据(README 行号)

> L3: High-throughput synthetic & pretraining dataset sifter in Rust and Python, powered by TypeSafe AI's Jev model (`jev-
> L65: - **Single-round-trip rubrics per row (speculative fan-out)**: Evaluates all rubric questions for a row concurrentl
> L160: |Jev `Choice` / `Score` / `Noul` judgments|TypeSafe System One (`api.typesafe.ai`)|~$4.20 per 100M tokens ($0.042/

## 星数曲线

```mermaid
xychart-beta
    title "AkashPriyadarshii/jev-curate 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-05", "2026-12-08"]
    y-axis "stars" 107 --> 118
    line [108, 110, 111, 112, 114, 115, 116, 117, 117]
```

2026-11-08 108 → 2026-12-08 117（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `24ce829857a7` · [字段定义](../../DATASET.md)*
