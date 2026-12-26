# SergiioB/xe-serve

⭐ 160 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护

**面向 Intel Arc Battlemage GPU 的 C++ LLM 推理引擎**

基于 Intel Level-Zero 构建的独立 C++20 LLM 推理引擎，为 Linux 上的 Intel Arc Battlemage 离散显卡提供预编译 AOT 内核，原生运行 EXL3 与 XeBit 量化权重，无需 oneAPI/SYCL/Python/PyTorch。以 OpenAI Chat、Anthropic Messages、OpenAI Responses 兼容 API 提供服务，支持无损投机解码、三层 MoE 专家流（VRAM→RAM→NVMe）、多卡张量/流水线/专家并行，可直接对接 claude、codex 等 coding agent 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C++20 + Level-Zero，无需 oneAPI/SYCL/Python/PyTorch 运行时
- 原生运行 Hugging Face EXL3 (mul1) 检查点，零离线转换，覆盖 11 个模型家族
- 暴露 OpenAI Chat / Anthropic Messages / OpenAI Responses 兼容 API
- 三层 VRAM→RAM→NVMe 专家流，支持 10–32 GB 显存与 16 GB RAM 主机，单卡 1M 上下文

## 适用场景

- 在 Intel Arc B570/B580/Pro B 系列显卡上本地部署运行大语言模型
- 为本地编码 agent（claude/codex/opencode）提供自托管推理后端
- 低显存/低内存 PC 上通过 NVMe 卸载运行大参数 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: xe-serve: Standalone C++20 Level-Zero Inference Engine for Intel Arc
> L14: `xe-serve` is a standalone C++20 LLM inference engine built directly on Intel Level-Zero with prebuilt, 0-spill Xe2
> L19: - **Quality-first serving:** exposes OpenAI Chat, Anthropic Messages (`/v1/messages`), and OpenAI Responses (`/v1/r

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 19 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 174
    line [18, 25, 39, 56, 69, 78, 87, 95, 108, 115, 125, 129, 134, 142, 150, 155, 157, 158, 160]
```

2026-12-06 18 → 2026-12-26 160（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `b8e4a87e64dc` · [字段定义](../../DATASET.md)*
