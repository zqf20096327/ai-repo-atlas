# davanstrien/saturate

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/davanstrien/saturate) · 个人维护

**给数据集做批量推理的库：自适应并发、可断点续跑、输出 Parquet**

面向任何 OpenAI 兼容端点的批量推理 Python 库：用户提供 to_request 与 parse 两个函数，pump() 负责剩余环节——并发窗口自适应调节、崩溃后按 id 精确跳过已完成行、失败行写成 error 行而非空洞。支持 HF Jobs 上由 Engine 启动并健康检查 vLLM/SGLang/llama.cpp，输出为可被任意 Parquet 工具读取的目录结构。面向需要跑 1 万至 100 万行规模推理任务的脚本作者与 coding agent，声明为 0.x 实验阶段，API 可能在不弃用的情况下变更。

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

- 自适应并发窗口，无需手动调参，可达最优固定窗口 83-100% 吞吐
- 崩溃后重跑仅处理剩余行，跨 Job 零重复
- 面向 coding agent 的 Stats JSON 诊断：瓶颈、截断、错误分组与修复提示
- 多 Job 无协调器分片写入同一输出目录，shard 按 id 哈希稳定分配

## 适用场景

- 对大型数据集批量跑 OCR、分类、抽取、嵌入或转录
- 批量任务中断后重新启动而不重复计费已完成行
- 让 coding agent 读取 JSON 诊断后自动调整参数并扩量
- 多 GPU Job 分片写入同一输出目录并行处理数据集

## 场景标签

 · 领域:LLM 基础设施/批量推理

## 证据(README 行号)

> L3: **Data → model → nicer data.** Crash-safe, self-tuning batch inference for any
> L32: Point `pump()` at any OpenAI-compatible server — vLLM, SGLang, llama.cpp, Ollama, an Inference
> L99: Writing the 15 lines of task glue (`to_request` and `parse`) for OCR, classification,

## 星数曲线

```mermaid
xychart-beta
    title "davanstrien/saturate 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-10", "2026-12-19", "2026-12-21"]
    y-axis "stars" 57 --> 63
    line [58, 59, 60, 61, 62]
```

2026-11-22 58 → 2026-12-21 62（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f6e9b3dd12fd` · [字段定义](../../DATASET.md)*
