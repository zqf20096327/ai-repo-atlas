# davanstrien/saturate

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/davanstrien/saturate) · 个人维护

**数据集批量推理工具：自适应并发、可断点续跑、输出 Parquet**

saturate 是面向数据集的批量推理 Python 库：将任意行集合发送到任意 OpenAI 兼容端点（自托管 vLLM/SGLang/llama.cpp/Ollama 或托管 API），用户只需提供 to_request 与 parse 两个函数。并发窗口自动调优，无需手设并发数；输出为可断点续传的 Parquet，崩溃后重跑只处理剩余行且无重复；支持多 Job 分片并行写入同一输出目录，并面向编码 agent 输出结构化 Stats JSON 诊断。当前为 0.x 实验版，API 可能无弃用期变更。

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

- 拥塞感知的自动并发调优，无需手动设定并发数
- 崩溃安全：kill -9 后重跑跳过已完成 id，零重复
- 支持 vLLM/SGLang/llama.cpp 等引擎在同一 Job 内启动与健康检查
- 面向编码 agent 输出一行 Stats JSON，含瓶颈诊断与截断/重试提示

## 适用场景

- 对十万至百万行数据集做 OCR、分类、抽取、嵌入或转录批量推理
- 在 HF Jobs 等平台多 GPU Job 分片并行处理数据集并发布到 Hub
- 让编码 agent 编写并运行可安全重跑的批量推理脚本

## 场景标签

 · 领域:LLM 基础设施/批量推理

## 证据(README 行号)

> L3: **Data → model → nicer data.** Crash-safe, self-tuning batch inference for any
> L32: Point `pump()` at any OpenAI-compatible server — vLLM, SGLang, llama.cpp, Ollama, an Inference
> L139: A coding agent can use the same `pump()` pattern across any bulk inference task and read

## 星数曲线

```mermaid
xychart-beta
    title "davanstrien/saturate 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-10", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 57 --> 63
    line [58, 59, 60, 61, 62, 62]
```

2026-11-24 58 → 2026-12-23 62（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b2d7ba0e50e0` · [字段定义](../../DATASET.md)*
