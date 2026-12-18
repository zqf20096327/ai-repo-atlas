# SergiioB/xe-serve

⭐ 125 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护

**面向 Intel Arc Battlemage GPU 的 C++20 LLM 推理引擎**

基于 Intel Level-Zero 的独立 C++20 LLM 推理引擎，为 Linux 上的 Intel Arc Battlemage 系列独显提供预构建 0-spill Xe2 内核包，直接读取 Hugging Face 上的 EXL3/XeBit 量化权重，支持 7 个模型家族（含多模态与 LoRA），通过 VRAM→RAM→NVMe 三级 MoE 流式机制在 10–16 GB 显卡与 16 GB 内存 PC 上运行大模型。对外提供 OpenAI Chat、Anthropic Messages 与 OpenAI Responses 三种 API，可对接 claude/codex 等编码 agent。依赖 libze1 与 g++/cmake，无需 oneAPI/SYCL/Python/PyTorch，提供 Docker 镜像。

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

- 直接运行 Hugging Face 公开 EXL3 权重，无需离线转换或大体积预处理
- VRAM→RAM→O_DIRECT NVMe 三级 MoE 专家流式与 NVMe 前缀缓存溢出
- 提供 OpenAI Chat / Anthropic Messages / OpenAI Responses 三种兼容 API 与 agent 对接命令
- 支持多 GPU --tp/--pp、MTP/推测解码与 1M token 单卡上下文（--kv-quant k8v4）

## 适用场景

- 在 Intel Arc B570/B580/Pro B50/B60/B65/B70 上本地部署 LLM 服务
- 让 claude/codex 等编码 agent 通过本地 OpenAI 兼容 API 调用自托管模型
- 小内存（16 GB RAM）PC 上通过 NVMe 流式运行大型 MoE 模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: **`xe-serve`** is a standalone C++20 LLM inference engine built directly on Intel **Level-Zero** with prebuilt, har
> L18: - **7 architectures + multimodal + agentic APIs:** Qwen4 (text + native vision + `--loop` + `--lora` + **Glimpse v1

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e4fc5a6eb035` · [字段定义](../../DATASET.md)*
