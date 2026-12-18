# SergiioB/xe-serve

⭐ 129 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护 · 中文 README

**面向 Intel Arc Battlemage GPU 的 C++20 LLM 推理引擎**

基于 Intel Level-Zero 构建的独立 C++20 推理引擎，面向 Linux 上的 Intel Arc Battlemage 独显（B570/B580/Pro B50/B60/B65/B65 Super/B70）。直接读取 Hugging Face EXL3 权重，无需 oneAPI/SYCL/Python/PyTorch，附带预编译 AOT kernel 包；通过 VRAM→RAM→NVMe 三级 MoE 流式与前缀缓存外溢支持 16GB 内存 PC。支持多模型架构、多模态与 LoRA，提供 OpenAI Chat、Anthropic Messages、OpenAI Responses 三类 API，并可一键对接编码 agent。限制：仅支持 Linux + 离散 Arc Battlemage GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接运行 Hugging Face 公开 EXL3 权重，无需离线转换或预烘焙
- 纯 C++20 二进制 + 预编译 0-spill Xe2 kernel 包，不依赖 oneAPI/SYCL/Python
- VRAM→RAM→O_DIRECT NVMe 三级 MoE 流式与 NVMe 前缀缓存外溢，覆盖 10–16GB 显存卡
- 提供 OpenAI/Anthropic/Responses 三种 API 及 agent 快速接入命令

## 适用场景

- 在 Intel Arc Battlemage 独显上本地部署并服务 LLM
- 为编码 agent（claude/codex/opencode）提供本地模型后端
- 在 16GB 内存或小显存 PC 上运行大参数 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: **`xe-serve`** is a standalone C++20 LLM inference engine built directly on Intel **Level-Zero** with prebuilt, har
> L17: - **Zero Intel oneAPI, SYCL, Python, or PyTorch:** Ships as a small C++20 binary (`g++` + `libze1`) + SHA-256-verif
> L19: - **8 architectures + multimodal + agentic APIs:** Qwen4 (text + native vision + `--loop` + `--lora` + **Glimpse v1

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 11 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 8 --> 135
    line [18, 25, 39, 56, 69, 78, 87, 95, 108, 115, 125]
```

2026-12-06 18 → 2026-12-18 125（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1f3a1e651cbf` · [字段定义](../../DATASET.md)*
