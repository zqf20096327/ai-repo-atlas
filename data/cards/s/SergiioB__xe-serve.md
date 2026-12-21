# SergiioB/xe-serve

⭐ 142 · C++ · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护

**面向 Intel Arc Battlemage GPU 的 C++20 LLM 推理引擎**

基于 Intel Level-Zero 构建的独立 C++20 LLM 推理引擎，面向 Linux 上的 Intel Arc Battlemage 独立显卡（B570/B580/Pro B50/B60/B65/B65 Super/B70）。直接读取 Hugging Face 公开 EXL3 权重并支持 XeBit 量化档位，覆盖 10 个模型架构与多模态；提供 OpenAI Chat、Anthropic Messages、OpenAI Responses 三种兼容 API 供编码 agent 接入。以预编译二进制、安装脚本或 Docker 镜像分发，无需 oneAPI/SYCL/Python/PyTorch；不支持 Windows、iGPU 与非 Battlemage GPU，需另用其关联运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++20 二进制 + AOT kernel 包，无需 oneAPI/SYCL/Python/PyTorch
- 原生 EXL3 与 XeBit 量化，直接读取 Hugging Face 公开权重
- 三级 VRAM→RAM→NVMe MoE 流式加载，支持 16 GB 内存 PC 与异构多卡
- 提供 OpenAI/Anthropic/Responses 三种兼容 API 与 agent 一键接入命令

## 适用场景

- 在 Intel Arc B580/B65 等卡上本地跑大模型推理服务
- 为 Claude Code/Codex 等编码 agent 提供本地模型 API 后端
- 在 16 GB 内存 PC 上通过 NVMe 卸载运行 MoE 大模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: **`xe-serve`** is a standalone C++20 LLM inference engine built directly on Intel **Level-Zero** with prebuilt, har
> L17: - **Zero Intel oneAPI, SYCL, Python, or PyTorch:** Ships as a small C++20 binary (`g++` + `libze1`) + SHA-256-verif
> L19: - **10 architectures + multimodal + agentic APIs:** **Meta Muse Glimmer 1.5 (`30B` dense hybrid SWA/Global-NoPE + 5

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 14 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6 --> 154
    line [18, 25, 39, 56, 69, 78, 87, 95, 108, 115, 125, 129, 134, 142]
```

2026-12-06 18 → 2026-12-21 142（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b66b1a3b9689` · [字段定义](../../DATASET.md)*
