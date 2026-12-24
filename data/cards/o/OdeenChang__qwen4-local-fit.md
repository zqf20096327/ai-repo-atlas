# OdeenChang/qwen4-local-fit

⭐ 23 · Python · 推送 2026-12-06 · [GitHub](https://github.com/OdeenChang/qwen4-local-fit) · [官网](https://odeenchang.github.io/qwen4-local-fit/) · 个人维护

**为 Qwen4-35B-A3B 本地部署计算内存占用并生成 llama.cpp 命令**

网页版计算器：按 GGUF 头逐张量解析字节占用，对 Qwen4-35B-A3B 做 VRAM + 系统 RAM + Engram NVMe SSD 三层内存核算，覆盖 21 种量化，并生成含 -ot 专家 offload 的 llama.cpp 命令。解码估算用 8GB RTX 5060 笔记本的冷启动 filled-context 实测曲线校准，非实测 GPU/量化标注为模型估算或外推。零依赖纯静态 HTML/CSS/ES modules，git clone 后本地起 http 服务运行；测试用 node 内置 test runner。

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

- 按官方 GGUF 头解析的逐张量字节级三层内存核算
- 生成含 -ot MoE 专家 offload 规则的 llama.cpp 命令
- RTX 5060 8GB 实测 decode 数据校准估算曲线
- 零依赖纯静态网页，另附 node 回归测试

## 适用场景

- 规划低显存笔记本上 Qwen4-35B-A3B 的量化与 offload 配置
- 获取匹配本机 VRAM/RAM 的 llama.cpp 启动命令
- 估算不同上下文长度下的峰值 VRAM/RAM 占用

## 场景标签

 · 领域:本地 LLM 部署工具

## 证据(README 行号)

> L3: **Byte-exact 3-Tier Memory Planner (GPU VRAM + System RAM + Engram NVMe SSD) & `llama.cpp` Command Generator for `Qw
> L5: > **Live Web Tool**: `https://odeenchang.github.io/qwen4-local-fit/`
> L41: - **Runtime**: `llama.cpp b12973 (CUDA 12.8)` · `unsloth/Qwen4-35B-A3B-GGUF (UD-IQ2_XXS + Engram IQ4_NL)`

## 星数曲线

```mermaid
xychart-beta
    title "OdeenChang/qwen4-local-fit 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 10 --> 24
    line [11, 15, 17, 18, 19, 20, 21, 22, 23, 23]
```

2026-12-05 11 → 2026-12-24 23（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ddb7a57f13d7` · [字段定义](../../DATASET.md)*
