# vllm-project/vllm-sail

⭐ 52 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/vllm-project/vllm-sail) · 组织维护 · 中文 README

**vLLM 连接 T-Head 真武 AI 芯片的硬件插件**

vLLM SAIL 是 vLLM 的硬件插件，将 vLLM 推理引擎接入 T-Head SAIL 软件栈：通过 HGGC 编译原生 PPU 内核，提供 FlashAttention/FlashMLA 等注意力后端、多种量化路径以及稠密与 MoE 模型的注册适配，接入标准 vLLM Python API 和 OpenAI 兼容服务器。要求 Zhenwu 810E/M890 AI 芯片、Linux、SAIL SDK 及 hgcc/CMake/Ninja 等构建工具，从源码安装，另提供无需 PPU 的测试工具链。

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

- 通过 vLLM 平台与通用插件入口点被自动发现
- PPU FlashAttention 2/3、FlashMLA 等注意力后端与 INT8/FP8/MXFP4 等量化路径
- 提供无需 PPU 即可运行的测试、内核生成与 CI 矩阵等开发者工具

## 适用场景

- 在 T-Head Zhenwu AI 加速器上运行 vLLM 推理与在线服务
- 面向真武芯片的模型集成与量化部署验证
- 为 PPU 后端做内核基准测试与性能调优

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: vLLM SAIL is a hardware plugin for vLLM.
> L14: It connects vLLM's inference engine to the SAIL software stack, bringing PPU
> L16: vLLM Python API and OpenAI-compatible server.

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-sail 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 33 --> 53
    line [34, 36, 37, 38, 40, 41, 43, 44, 46, 48, 49, 50, 52, 52]
```

2026-12-03 34 → 2027-01-02 52（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f95d1fca46b8` · [字段定义](../../DATASET.md)*
