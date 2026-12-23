# nathansutton/chad

⭐ 144 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/nathansutton/chad) · 个人维护

**在 Apple Silicon Mac 上本地运行的编码 agent，无需 API key**

chad 是一个完全运行在 Apple Silicon Mac 上的编码 agent，通过 MLX 推理，使用单一 Qwen4-35B-A3B 模型（约 27 GB 下载），无需 API key。agent 循环直接持有后端进程而非走标准 /completions 端点，以保持 KV cache 稳定；权重为 Unsloth 的 GGUF 量化格式原生读入 MLX。以 PyPI 包 chad-code 分发，可通过 uvx 运行；附带 prove 离线冒烟测试和 chad-bench 吞吐基准。限制：需要 24 GB 以上内存的 Apple Silicon，不支持自选模型，不面向数据中心级前沿模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MLX 与定制 Metal 内核在 Apple Silicon 上本地推理
- 单一模型（Qwen4-35B-A3B）+ 紧耦合 agent 循环，无 API key
- M4 Pro 上基准读取约 415 tokens/秒、写入超 100 tokens/秒
- 自带 prove 冒烟测试与 chad-bench 性能基准工具

## 适用场景

- 在没有独立 GPU 的 MacBook Pro 上让本地模型修复失败的测试
- 离线/无 API key 环境下进行受监督的编码任务
- 复现或测量本机上的本地模型吞吐数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: chad is a coding agent that runs entirely on an Apple Silicon Mac via
> L11: MLX. One 35B model and no API key.
> L32: **1 capable model**. `Qwen4-35B-A3B`. This isn't the frontier, but you probably aren't solving frontier problems. F

## 星数曲线

```mermaid
xychart-beta
    title "nathansutton/chad 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-07", "2026-12-23"]
    y-axis "stars" 143 --> 146
    line [144, 145, 144, 144]
```

2026-11-24 144 → 2026-12-23 144（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5757b2846116` · [字段定义](../../DATASET.md)*
