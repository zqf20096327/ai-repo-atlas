# SergiioB/xe-serve

⭐ 155 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护

**面向 Intel Arc Battlemage GPU 的 C++ LLM 推理引擎**

基于 Intel Level-Zero 的 C++20 独立 LLM 推理引擎，针对 Linux 下的 Intel Arc Battlemage 独显（B570/B580/Pro B50/B60/B65/B65 Super/B70）预编译 Xe2 kernel。直接读取 Hugging Face 的 EXL3 (mul1) 检查点，支持 10 个模型架构、多模态、视觉、LoRA 与多种无损投机解码路径；对外提供 OpenAI Chat、Anthropic Messages、OpenAI Responses 三种 API，并可将本地服务直接接入 claude/codex 等编码 agent。通过 VRAM→RAM→NVMe 三级 MoE 流式加载支持 16 GB 内存 PC 与多卡。不依赖 oneAPI/SYCL/Python/PyTorch。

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

- 原生加载 Hugging Face EXL3 (mul1) 检查点，覆盖 9 个 EXL3 模型家族，无需离线权重转换
- 纯 C++20 二进制 + 预编译 AOT kernel 包，无需 oneAPI/SYCL/Python/PyTorch
- VRAM→RAM→O_DIRECT NVMe 三级 MoE 流式与 NVMe prefix-cache 溢出，适配 10–32 GB 显存与 16 GB 内存 PC
- 提供 OpenAI Chat / Anthropic Messages / OpenAI Responses 三种 API，可用 xe-serve agent 接入编码 agent

## 适用场景

- 在 Intel Arc Battlemage 显卡上本地运行量化 LLM 并以 OpenAI 兼容 API 提供服务
- 给 claude/codex/opencode 等编码 agent 接入本地模型后端
- 在 16 GB 内存、10–16 GB 显存的 PC 上通过 MoE 流式运行较大模型
- 多卡 Arc 机器上用 TP/PP 并行服务超大参数模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: **`xe-serve`** is a standalone C++20 LLM inference engine built directly on Intel **Level-Zero** with prebuilt, har
> L17: - **Zero Intel oneAPI, SYCL, Python, or PyTorch:** Ships as a small C++20 binary (`g++` + `libze1`) + SHA-256-verif
> L19: - **10 architectures + multimodal + agentic APIs:** **Meta Muse Glimmer 1.5 (`30B` dense hybrid SWA/Global-NoPE + 5

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 16 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5 --> 168
    line [18, 25, 39, 56, 69, 78, 87, 95, 108, 115, 125, 129, 134, 142, 150, 155]
```

2026-12-06 18 → 2026-12-23 155（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `b1aba7f10de4` · [字段定义](../../DATASET.md)*
