# zephel01/Abyss

⭐ 105 · Cuda · MIT · 推送 2027-01-01 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**单张消费级 GPU 运行 50-280 GB MoE 大模型的推理引擎**

面向个人 PC 的 MoE 大模型推理引擎：将高频专家驻留 VRAM、次级专家驻留固定 RAM、其余存放 NVMe SSD，并按对话需要搬运，使超出显存容量的模型可用速度运行。提供浏览器聊天界面与 OpenAI/Anthropic 兼容 API，支持思考与工具调用。安装脚本会检查硬件、在 .venv 安装 Python 依赖、按 GPU 编译引擎、下载并校验模型 SHA-256，支持 Linux 与 Windows 11，CUDA 与 ROCm 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家分层分布于 VRAM/RAM/NVMe SSD 的 offloading 机制
- 提供 OpenAI/Anthropic 兼容 API 与浏览器聊天界面
- 按 GPU 显存+内存组合给出模型量化文件选型表（KL 对比）
- 支持 CUDA、ROCm 及 DGX Spark（ARM64）平台

## 适用场景

- 在 12-32 GB 显存的单卡 PC 上本地运行超大 MoE 模型
- 通过本地 OpenAI 兼容 API 接入自己的应用
- AMD 显卡（ROCm）本地部署大模型

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L133: 3. compiles the engine for your GPU (`120a` on RTX 50)

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 54 --> 108
    line [58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 87, 88, 89, 90, 97, 100, 101, 104, 104]
```

2026-12-04 58 → 2027-01-02 104（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `311852750734` · [字段定义](../../DATASET.md)*
