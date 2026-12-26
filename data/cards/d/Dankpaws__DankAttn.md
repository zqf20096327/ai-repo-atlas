# Dankpaws/DankAttn

⭐ 43 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Dankpaws/DankAttn) · [官网](https://bench.dankpaws.com) · 个人维护

**Apple Silicon 本地 LLM 推理引擎，含 OpenAI 兼容服务**

用 Objective-C++ 与 Metal 编写的本地推理引擎，提供 OpenAI/Anthropic 兼容服务器，面向想在 Mac 上本地运行 Qwen4-35B-A3B、NemoChonk 等 MoE 模型的开发者。机制上要求推测解码逐 token 校验、并发请求逐请求一致、量化包对照全精度基准（KL 散度等）并公开日志。通过 curl 安装脚本与 CLI 管理模型包，需要 Apple Silicon + Metal 4、Xcode CLT 与 Python 3.11+；部分芯片路径默认禁用，旧模型包（Hy4-flash 等）已退役或不再维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推测解码逐 token 校验，开关推测输出一致（T=0/T=1 均 exact）
- OpenAI/Anthropic 兼容 API，含 grammar 约束工具调用、logprobs、/v1/infill 与 /v1/parallel
- 量化包对照全精度测量（KL 散度、top-1 一致率），原始日志公开发布
- SSD prefix 缓存支持 227K 会话 0.6 秒恢复（PR #37 数据）

## 适用场景

- 在 32–96 GB 内存的 Mac 上本地运行 Qwen4/NemoChonk 模型
- 为本地编码 agent 提供带工具调用与结构化输出的推理后端
- 单机运行多 agent 会话池并共享前缀缓存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: DankAttn is a Metal 4 inference engine written in Objective-C++ and Metal, with an OpenAI- and Anthropic-compatible
> L95: Requires an Apple Silicon Mac with Metal 4, Xcode Command Line Tools, and **Python 3.11+**. The installer tracks th

## 星数曲线

```mermaid
xychart-beta
    title "Dankpaws/DankAttn 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 27 --> 44
    line [28, 29, 30, 37, 38, 39, 42, 43, 43]
```

2026-12-10 28 → 2026-12-26 43（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3475f8aad026` · [字段定义](../../DATASET.md)*
