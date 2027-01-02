# davanstrien/saturate

⭐ 63 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/davanstrien/saturate) · 个人维护

**面向数据集的批量推理库：输入行，经 OpenAI 兼容端点，输出可断点续写的 Parquet**

Python 库，提供对任意 OpenAI 兼容端点的批量推理：自适应并发调节（AdaptiveClient/Auto/AdaptiveLimiter，从吞吐、延迟、线占用与背压中估算并行窗口）、崩溃安全的检查点与按 ID 精确续跑、多种输出 sink（固定 schema 的 ParquetSink、无 schema 的 JsonlSink、逐行文件的 FileSink 或自定义 Sink）。输入支持 Python 可迭代对象、HF Dataset、Parquet 文件与对象存储桶。面向需要在自有脚本或编码 agent 作业中批量标注/转换数据集的开发者；声明为 0.x 实验版，API 可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自适应并发调节，无需手工调参
- 崩溃安全检查点与去重续跑（跨 Job 生效）
- 多种输出 sink：Parquet/JSONL/逐行文件/自定义 Sink
- AGENT=1 模式输出单行 JSON 供编码 agent/CI 解析

## 适用场景

- 批量给 HF 数据集增列（分类、OCR、嵌入等）
- 长时间批任务中断后无损续跑
- 在 HF Jobs GPU 作业中由编码 agent 发起批量推理
- 多 Job 分片写同一输出目录的规模化批处理

## 场景标签

 · 领域:LLM 基础设施/批量推理

## 证据(README 行号)

> L3: **Data → model → nicer data.** Crash-safe, self-tuning batch inference for any OpenAI-compatible
> L33: Point `pump()` at any OpenAI-compatible server (vLLM, SGLang, llama.cpp, Ollama, TEI, or a hosted
> L48: **On Hugging Face Jobs (or no server running)?** Swap in `dataset_rows` and an `hf://` output,

## 星数曲线

```mermaid
xychart-beta
    title "davanstrien/saturate 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-19", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 58 --> 64
    line [59, 60, 61, 62, 63, 63]
```

2026-12-03 59 → 2027-01-02 63（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6335831c62d9` · [字段定义](../../DATASET.md)*
