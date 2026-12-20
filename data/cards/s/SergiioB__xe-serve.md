# SergiioB/xe-serve

⭐ 134 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/SergiioB/xe-serve) · 个人维护

**面向 Intel Arc Battlemage GPU 的 C++ LLM 推理引擎**

直接构建在 Intel Level-Zero 上的独立 C++20 LLM 推理引擎，预编译 Xe2 0-spill 内核包，无需 oneAPI/SYCL/Python/PyTorch。直接读取 Hugging Face 公开 EXL3 检查点与 XeBit 量化权重，支持 9 个模型家族、多模态、LoRA、MTP 投机解码与多卡并行；通过 VRAM→RAM→NVMe 三级 MoE 流式加载覆盖 10–16 GB 显存显卡。对外提供 OpenAI Chat、Anthropic Messages 与 OpenAI Responses 三种 API，仅支持 Linux 与独立 Arc Battlemage 显卡。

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

- 直接运行 Hugging Face 公开 EXL3 权重，无需离线转换步骤
- 三级 VRAM→RAM→O_DIRECT NVMe MoE 流式与 NVMe 前缀缓存溢出
- 同时提供 OpenAI Chat、Anthropic Messages、OpenAI Responses API 及 agent 直连命令
- 纯 C++20 二进制 + SHA-256 校验的 AOT 内核包，apt 装依赖即可运行

## 适用场景

- 在 B570/B580/Pro B50/B60/B65/B70 等 Arc 显卡上本地部署 LLM 服务
- 16 GB 内存的家用 PC 上运行 MoE 大模型推理
- 为编码 agent 提供本地 OpenAI/Anthropic 兼容 API 后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: **`xe-serve`** is a standalone C++20 LLM inference engine built directly on Intel **Level-Zero** with prebuilt, har
> L19: - **9 architectures + multimodal + agentic APIs:** Qwen4 (text + native vision + `--loop` + `--lora` + **Glimpse v1

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/xe-serve 星数(近 13 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 7 --> 145
    line [18, 25, 39, 56, 69, 78, 87, 95, 108, 115, 125, 129, 134]
```

2026-12-06 18 → 2026-12-20 134（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `fffd446dd711` · [字段定义](../../DATASET.md)*
