# davanstrien/saturate

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/davanstrien/saturate) · 个人维护

**数据集批量推理库：对接 OpenAI 兼容端点，输出可恢复的 Parquet**

Python 库，对任意 OpenAI 兼容端点做批量推理：为数据集的每一行生成请求，自动调整并行请求数（自适应窗口）以匹配端点吞吐，无需手动设置并发数。失败行记录为持久化的 error row，重跑时按 id 跳过已完成行、不产生重复；结果以 append-only Parquet 流式写出，支持 hf://dataset 与 bucket 输出。提供 Engine 辅助在同一进程内启动模型服务器（vLLM/SGLang 等），亦可直接指向已运行服务器或托管 API。声明为 Experimental，0.x 版本 API 可能在无弃用期的情况下变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 拥塞感知的自适应并发窗口，可按端点指标（vLLM/SGLang/llama.cpp/TensorRT-LLM）优化决策
- 崩溃安全：kill -9 后重跑同一命令可精确跳过已完成 id，无重复行
- 失败行写入为 durable error row，支持 retry_errors 与 healing 机制
- 默认输出 Parquet，支持 HF dataset repos 与 bucket 两种写入目标

## 适用场景

- 把整个数据集或 bucket 里的文件批量跑一遍模型（分类/嵌入/转录/OCR）
- 对自建 vLLM/SGLang 端点跑大批量推理且需断点续跑
- 用托管 API（无 GPU）对数据行做批量处理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Data → model → nicer data.** A Python library for fast, crash-safe batch inference
> L23: Point `pump()` at a server you run (vLLM, SGLang, llama.cpp, TEI), an Inference Endpoint
> L97: - **No concurrency number.** The window tunes itself to the endpoint (see

## 星数曲线

```mermaid
xychart-beta
    title "davanstrien/saturate 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-10", "2026-12-19"]
    y-axis "stars" 55 --> 62
    line [56, 58, 59, 60, 61]
```

2026-11-20 56 → 2026-12-19 61（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c9ec1f321221` · [字段定义](../../DATASET.md)*
