# zephel01/Abyss

⭐ 88 · Cuda · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zephel01/Abyss) · [官网](https://huggingface.co/zephel01) · 个人维护

**单消费级 GPU 运行 50-280GB MoE 大模型的本地推理引擎**

面向单 PC 的 MoE 模型推理引擎：将常用专家驻留 VRAM、次级专家置于锁定内存、其余放在 NVMe SSD，按对话需求调度。提供浏览器聊天界面及 OpenAI/Anthropic 兼容 API，支持 thinking 与 tool calls。通过 setup 脚本按 GPU/RAM 规模选量化文件、下载 GGUF、编译引擎并生成启动工具；另含 DFlash 2 drafter、QSA indexer 等加速机制。Windows 与 Linux（Ubuntu 测试）可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家分层放置于 VRAM/RAM/NVMe SSD，单卡运行超过显存容量的模型
- 提供 OpenAI/Anthropic 兼容 API 与浏览器聊天，本地运行
- 按 GPU+RAM 规格提供对应量化 GGUF，一条命令完成设置
- 支持 NVIDIA CUDA、AMD ROCm/HIP 与 DGX Spark

## 适用场景

- 在 12-32 GB 显存的消费级显卡上本地运行大体积 MoE 模型
- 通过 OpenAI 兼容 API 将本地模型接入自有应用
- 按自身 GPU/RAM 配置选择合适的量化文件并一键部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L23: Abyss is an inference engine for large mixture-of-experts (MoE) models on one PC. It keeps the most-used experts in
> L25: model larger than your GPU runs at usable speed. You get a browser chat and OpenAI- / Anthropic-compatible APIs, wi
> L143: |GPU|NVIDIA: RTX 5090 32 GB and RTX 3090 measured, DGX Spark (GB10); a V100 (sm_70) is reported to build from sour

## 星数曲线

```mermaid
xychart-beta
    title "zephel01/Abyss 星数(近 21 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 39 --> 92
    line [43, 44, 47, 50, 54, 55, 56, 57, 58, 60, 61, 66, 72, 76, 79, 81, 82, 85, 88, 87, 88]
```

2026-11-23 43 → 2026-12-22 88（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `359ed2e08af6` · [字段定义](../../DATASET.md)*
