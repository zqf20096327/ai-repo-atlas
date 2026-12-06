# davanstrien/saturate

⭐ 59 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/davanstrien/saturate) · 个人维护

**数据集批量推理 Python 库：任意 OpenAI 兼容端点跑完每行**

面向需要把数据集（或存储桶文件）逐行送入模型的开发者：给出 row→request 与 response→columns 两个函数，其余由库处理——拥塞感知的自适应并发窗口、重试、崩溃安全输出与断点续跑。输出为可追加的 resumable parquet，失败行记录为持久错误行，支持 hf:// 数据集仓库与桶两种输出目标，另提供 Engine 辅助在同进程拉起模型服务器，及可组合的 pump/through 层。README 声明处于实验阶段，0.x 版本 API 可能无弃用期直接变更。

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

- 拥塞感知并发窗口自调优，无需手动设置并发数
- 崩溃安全输出与精确续跑：kill -9 后重跑同一命令不重复、不遗漏
- 失败行持久化为错误行，支持 retry_errors 与 healing
- 支持 vLLM/SGLang/llama.cpp/TEI 等任意 OpenAI 兼容端点

## 适用场景

- 用自有 GPU 服务器批量 OCR 整个扫描语料库
- 对千万级文本批量生成嵌入或分类标签
- 无 GPU 时通过托管 API 跑数据集推理
- 数据管道中作为可恢复的推理步骤嵌入 datatrove 等框架

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Data → model → nicer data.** A Python library for crash-safe, self-tuning batch inference
> L9: Point it at a server you run (vLLM, SGLang, llama.cpp, TEI), an Inference Endpoint, or a
> L12: handles everything between: how many requests to keep in flight (congestion-aware, like TCP

## 星数曲线

```mermaid
xychart-beta
    title "davanstrien/saturate 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-12-06"]
    y-axis "stars" 10 --> 63
    line [14, 43, 49, 53, 54, 55, 56, 58, 59, 59]
```

2026-11-02 14 → 2026-12-06 59（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c55748d2c946` · [字段定义](../../DATASET.md)*
