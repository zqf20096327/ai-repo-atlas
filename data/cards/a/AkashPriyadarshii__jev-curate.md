# AkashPriyadarshii/jev-curate

⭐ 119 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/AkashPriyadarshii/jev-curate) · [官网](https://jev-curate.vercel.app) · 个人维护

**面向微调数据构建者的高吞吐 Parquet/JSONL 数据集筛选 CLI**

以 Rust 流式核心加 Python 绑定实现的数据集筛选工具：读取 Parquet 与 JSONL，通过单轮并发请求对每行执行全部评分项（Noul 概率、Score、Choice 判定），输出 clean/rejected/errors/audit/manifest 五类文件。提供三个内置 YAML 评分预设与自定义评分配置，支持断点续跑、--dry-run 本地预筛（零 API 调用）、密钥扫描。评估采用 fail-closed 策略：置信度不足即拒绝。限制：依赖 TypeSafe Jev 模型的付费 API（--dry-run 除外），无本地向量库能力，v0.3.0-beta 处于实验阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单轮 speculative fan-out：每行一次 HTTP 请求并发评估全部评分项
- 三类内置预设（reasoning-math/anti-sycophancy/code-correctness）与自定义 YAML 评分
- --resume 断点续跑、--dry-run 零 API 本地预筛与 secret_scan
- 同时提供 Rust CLI（cargo）与 Python 绑定（pip/maturin）

## 适用场景

- 微调前从大规模 Parquet/JSONL 语料中筛除低质量行
- 按自定义评分标准批量审计训练数据的推理深度或代码完整性
- 在发送 API 请求前本地剔除敏感信息和畸形行

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: High-throughput synthetic & pretraining dataset sifter in Rust and Python, powered by TypeSafe AI's Jev model (`jev-
> L65: - **Single-round-trip rubrics per row (speculative fan-out)**: Evaluates all rubric questions for a row concurrentl
> L160: |Jev `Choice` / `Score` / `Noul` judgments|TypeSafe System One (`api.typesafe.ai`)|~$4.20 per 100M tokens ($0.042/

## 星数曲线

```mermaid
xychart-beta
    title "AkashPriyadarshii/jev-curate 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 115 --> 120
    line [116, 117, 118, 117, 119, 119]
```

2026-12-04 116 → 2027-01-02 119（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `912b78acf9b1` · [字段定义](../../DATASET.md)*
