# vllm-project/vllm-sail

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/vllm-project/vllm-sail) · 组织维护 · 中文 README

**为 vLLM 接入平头哥真武 AI 加速器的硬件插件**

vLLM SAIL 是 vLLM 的硬件插件，通过平台与通用插件入口点被 vLLM 发现加载，将 SAIL 软件栈的 PPU 内核、注意力后端、量化与模型适配接入标准 vLLM Python API 及 OpenAI 兼容服务器。支持 HGGC 编译原生内核、PPU FlashAttention、多种量化路径与稠密/MoE 模型注册。要求真武 810E/M890 芯片、Linux、Python 3.10–3.13、SAIL SDK 与 hgcc 等构建工具链，从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接 vLLM 推理引擎与 SAIL 软件栈，提供 PPU 内核与注意力后端
- 支持 BF16/FP16、INT8、FP8、MXFP4 等量化路径及加载时在线量化
- 提供无需 PPU 即可运行的测试与可复现内核生成等开发者工具
- 通过 OpenAI 兼容服务器提供在线服务

## 适用场景

- 在真武 AI 加速器上运行 vLLM 推理服务
- 为稠密与 MoE 模型在 PPU 上部署推理后端
- 验证加速器环境、内核与模型正确性

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: vLLM SAIL is a hardware plugin for vLLM.
> L15: vLLM Python API and OpenAI-compatible server.
> L25: compute paths. vLLM discovers the installed plugin through its platform and

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-sail 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-07"]
    y-axis "stars" 13 --> 39
    line [15, 22, 24, 25, 27, 29, 30, 31, 32, 33, 34, 36, 37]
```

2026-11-07 15 → 2026-12-07 37（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `87c20aab319f` · [字段定义](../../DATASET.md)*
