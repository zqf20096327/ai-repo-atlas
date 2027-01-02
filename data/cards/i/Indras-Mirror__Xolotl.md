# Indras-Mirror/Xolotl

⭐ 650 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Indras-Mirror/Xolotl) · [官网](https://indrasmirror.au/blog-xolotl-frontier-models-one-gaming-pc) · 个人维护

**单台游戏 PC 上运行前沿 MoE 大模型的本地推理引擎与服务**

Xolotl 是一个 Linux/Windows 上的本地 LLM 推理引擎与服务器，为 DeepSeek-V4.1-Flash、Qwen4-35B-A3B、GLM-5.3、ERNIE-5.5 等一系列 MoE 模型提供自研引擎，支持自有的 XQ/XQ-EXL3 量化格式与 GGUF、EXL3，并暴露 OpenAI 与 Anthropic 兼容接口。机制包括第二张显卡存放专家（不切分层）、NVMe 直读、运行时 LoRA、Kintsugi 修复、MTP 草稿等，安装脚本会按硬件自调优。限制：XQ 系列文件不能用于上游 llama.cpp/Ollama/LM Studio；目标硬件为 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RTX 4090+3060 上以约 60 tok/s 运行 552B 的 DeepSeek-V4.1-Flash（512K 上下文）
- 自有 XQ / XQ-EXL3 量化与 EXL3/GGUF 格式支持，运行时 LoRA 与专家分层
- OpenAI 与 Anthropic 兼容 API 服务器，一条命令安装并按硬件自调优
- xol-release 机制：模型临时让出 GPU 给渲染/训练等任务后自动恢复

## 适用场景

- 在单张或两张消费级 NVIDIA 显卡上本地运行超大 MoE 模型
- 通过 OpenAI 兼容接口把本地模型接入现有应用
- 让本地大模型在对话间隙调度渲染、训练等 GPU 任务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  DeepSeek-V4.1-Flash 1214, all 552 billion parameters, on one gaming PC at about 60 tok/s (RTX 4090 + 3060, DSpark; 
> L20: > - **XQ, XQT and XQ-EXL3 files need Xolotl's engines**, not upstream llama.cpp, Ollama or LM Studio: they use trel
> L30: curl -fsSL https://raw.githubusercontent.com/Indras-Mirror/Xolotl/main/install.sh | sh

## 星数曲线

```mermaid
xychart-beta
    title "Indras-Mirror/Xolotl 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 580 --> 656
    line [586, 587, 590, 598, 599, 601, 603, 606, 610, 614, 615, 620, 621, 627, 631, 632, 633, 634, 636, 638, 639, 642, 641, 647, 650, 650]
```

2026-12-03 586 → 2027-01-02 650（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d56c73959740` · [字段定义](../../DATASET.md)*
