# OdeenChang/qwen4-local-fit

⭐ 22 · Python · 推送 2026-12-06 · [GitHub](https://github.com/OdeenChang/qwen4-local-fit) · [官网](https://odeenchang.github.io/qwen4-local-fit/) · 个人维护

**为本地部署者计算 Qwen4-35B-A3B 内存适配并生成 llama.cpp 命令**

面向 Qwen4-35B-A3B 的三层（GPU VRAM + 系统 RAM + NVMe SSD）内存适配计算器与 llama.cpp 命令生成器，以纯静态网页形式提供线上工具。其数据从 Hugging Face 官方 GGUF 头逐字节解析得出，覆盖各量化档位的张量字节数；针对该模型的 20.5B Engram 延迟 SSD 卸载、MoE 专家 -ot 卸载与混合注意力 KV Cache 三类架构特性进行计算，并在 RTX 5060 8GB 笔记本上给出实测吞吐数据。零依赖，git clone 后用任意静态服务器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐字节解析 GGUF 头得到各量化档位张量内存分布
- 生成 -ot 专家卸载的 llama.cpp 命令
- 附 RTX 5060 8GB 实测 VRAM/RAM/吞吐数据表
- 零依赖纯静态页面，可本地运行

## 适用场景

- 在 8GB 显存笔记本上规划 Qwen4-35B-A3B 的量化与卸载方案
- 选择量化档位前估算 VRAM/RAM/SSD 占用
- 获取针对 MoE 模型的 llama.cpp -ot 命令行参数

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Byte-exact 3-Tier Memory Planner (GPU VRAM + System RAM + Engram NVMe SSD) & `llama.cpp` Command Generator for `Qw
> L5: > **Live Web Tool**: `https://odeenchang.github.io/qwen4-local-fit/`
> L52: Zero dependencies, pure static HTML/CSS/ES modules:

## 星数曲线

```mermaid
xychart-beta
    title "OdeenChang/qwen4-local-fit 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 10 --> 22
    line [11, 15, 17, 18, 19, 20, 21, 21]
```

2026-12-05 11 → 2026-12-19 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3ab049ddfe5b` · [字段定义](../../DATASET.md)*
