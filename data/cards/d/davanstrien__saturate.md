# davanstrien/saturate

⭐ 59 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/davanstrien/saturate) · 个人维护

**把数据集逐行批量跑过任意 OpenAI 兼容端点的推理工具**

saturate 是一个 Python 批量推理工具：将数据集的每一行或 bucket 中的每个文件通过用户指定的 OpenAI 兼容端点（vLLM、SGLang、TEI、Inference Endpoint 等）处理，输出可恢复的 parquet 数据集而非逐条响应。核心机制是拥塞感知的自适应并发窗口（类似 TCP 自动探测端点可持续吞吐），并处理重试、崩溃安全写入与断点续跑；失败行记录为持久 error row，重跑同一命令自动跳过已完成的 id。用途包括 OCR、嵌入、分类、抽取、翻译、合成等批量处理。README 标注为实验性，0.x 版本 API 可能无弃用期变更。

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

- 拥塞感知自适应并发窗口，无需手动设置并发数
- 崩溃安全与断点续跑：kill 后重跑同一命令不重复不遗漏
- 失败行持久记录为 error row，支持 retry_errors 与 healing
- 输出 append-only parquet，可发布到 hf:// 数据集或 bucket

## 适用场景

- 把整批页面扫描做 OCR 并输出为 parquet 数据集
- 对千万级文本批量生成嵌入向量
- 用自建 vLLM/SGLang 服务批量做分类、抽取或翻译
- 在 HF Jobs 上单进程启动模型并灌完整个数据集

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: not a pile of responses. Any OpenAI-compatible endpoint in the middle.
> L11: how many requests to keep in flight (congestion-aware, like TCP — it finds the endpoint's
> L185: You never need `Engine`. Any server that speaks the OpenAI HTTP API — vLLM, SGLang,

## 星数曲线

```mermaid
xychart-beta
    title "davanstrien/saturate 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-12-03"]
    y-axis "stars" 10 --> 63
    line [14, 43, 49, 53, 54, 55, 56, 58, 59, 59]
```

2026-11-02 14 → 2026-12-03 59（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7d1fcc435d07` · [字段定义](../../DATASET.md)*
