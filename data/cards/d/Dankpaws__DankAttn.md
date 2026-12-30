# Dankpaws/DankAttn

⭐ 43 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Dankpaws/DankAttn) · [官网](https://bench.dankpaws.com) · 个人维护

**Apple Silicon 上的 Metal 4 本地 LLM 推理引擎**

用 Objective-C++ 与 Metal 编写的本地推理引擎，内置 OpenAI/Anthropic 兼容 API 服务器，面向在 Mac 上运行 Qwen4 与 NemoChonk 模型包的开发者。机制包括投机解码逐 token 校验、连续批处理隔离各请求输出、量化质量以 KL 散度等指标实测并公布原始日志。限制：需 Apple Silicon 与 Metal 4，模型包按统一内存大小分级，M4 Max 上 Qwen4 默认禁用。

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

- OpenAI 与 Anthropic 兼容 API 服务器（默认端口 :8344/:8345）
- 投机解码与批处理均以逐 token/逐请求输出一致性为发布门槛
- 量化质量实测（KL 散度、top-1 一致率）并公布原始日志
- SSD 前缀缓存：227K 对话可在 0.6 秒恢复（PR #37）

## 适用场景

- 在 Mac 上本地运行并调用量化 MoE 模型包
- 为编码 agent 提供长上下文本地推理端点
- 在一台 Mac 上跑多 agent 并发会话池

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: DankAttn is a Metal 4 inference engine written in Objective-C++ and Metal, with an OpenAI- and Anthropic-compatible
> L95: Requires an Apple Silicon Mac with Metal 4, Xcode Command Line Tools, and **Python 3.11+**. The installer tracks th
> L100: curl -fsSL https://raw.githubusercontent.com/Dankpaws/DankAttn/main/install.sh | sh

## 星数曲线

```mermaid
xychart-beta
    title "Dankpaws/DankAttn 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30"]
    y-axis "stars" 27 --> 44
    line [28, 29, 30, 37, 38, 39, 42, 43, 43]
```

2026-12-10 28 → 2026-12-30 43（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a81729374067` · [字段定义](../../DATASET.md)*
