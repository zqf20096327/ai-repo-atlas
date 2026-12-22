# Dankpaws/DankAttn

⭐ 38 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Dankpaws/DankAttn) · [官网](https://bench.dankpaws.com) · 个人维护

**给 Apple Silicon 用户的本地 LLM 推理引擎，带正确性校验**

用 Objective-C++ 与 Metal 编写的本地推理引擎，内置 OpenAI 与 Anthropic 兼容服务器，通过 curl 安装脚本安装、CLI 拉取预打包模型运行。机制上要求投机解码逐 token 验证、并发请求与单请求输出一致、量化包对照全精度参考发布 KL 散度等测量日志。限制：仅覆盖已列 Mac 机型，M4 Max 上 Qwen4 默认禁用，其他 Apple Silicon 未验证。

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

- 逐 token 验证的投机解码（DFlash2/MTP/PLE n-gram/burst edit），开关投机输出一致
- 预打包模型附带量化质量测量（KL 散度、top-1 一致率），原始日志公开发布
- SSD 前缀缓存支持 227K token 会话 0.6 秒恢复
- OpenAI 与 Anthropic 兼容 API，支持 grammar 约束工具调用与 logprobs

## 适用场景

- 在 Mac 上本地运行 Qwen4-35B-A3B / Hy4-flash 服务编程 agent
- 需要量化后输出与全精度一致证明的本地推理
- 单台 Mac 上跑多 agent 长会话池

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L11: DankAttn is a Metal 4 inference engine written in Objective-C++ and Metal, with an OpenAI- and Anthropic-compatible
> L69: Requires an Apple Silicon Mac with Metal 4, Xcode Command Line Tools, and **Python 3.11+**. The installer tracks th

## 星数曲线

```mermaid
xychart-beta
    title "Dankpaws/DankAttn 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 27 --> 39
    line [28, 29, 30, 37, 38, 38]
```

2026-12-10 28 → 2026-12-22 38（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e8e28da3c69c` · [字段定义](../../DATASET.md)*
