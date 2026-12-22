# davanstrien/saturate

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/davanstrien/saturate) · 个人维护

**对任意 OpenAI 兼容端点批量推理数据集的 Python 库**

saturate 提供 pump() 接口：输入数据行，指向任一 OpenAI 兼容服务器（vLLM、SGLang、llama.cpp、Ollama、托管 API），用户编写 to_request 与 parse 两个函数完成 OCR、分类、抽取、嵌入、转录等任务。核心机制为自调节并发的 AdaptiveLimiter、基于 id 的断点续跑与去重、错误行落盘可重试、shard 分片多 Job 无协调器写同一输出目录。以 pip/uv 安装，处于 0.x 实验阶段，API 可能未经弃用流程直接变更。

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

- 拥塞感知的自适应并发窗口，无需手动调参
- kill -9 后重跑同一命令可精确续跑且零重复
- 错误记录为可恢复的 error 行，支持 retry_errors 修复
- 检测 coding agent 环境变量时输出单行 Stats JSON 诊断

## 适用场景

- 对数万到百万级数据集跑 OCR 或分类的批量推理
- 在 HF Jobs 上多 GPU Job 分片写同一输出目录
- 让 coding agent 读取 Stats JSON 自行诊断瓶颈并扩大规模

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Data → model → nicer data.** Crash-safe, self-tuning batch inference for any
> L32: Point `pump()` at any OpenAI-compatible server — vLLM, SGLang, llama.cpp, Ollama, an Inference
> L84: - **Pick a concurrency number.** The window tunes itself to the endpoint

## 星数曲线

```mermaid
xychart-beta
    title "davanstrien/saturate 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-10", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 57 --> 63
    line [58, 59, 60, 61, 62, 62]
```

2026-11-23 58 → 2026-12-22 62（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bffb0fdeba8b` · [字段定义](../../DATASET.md)*
