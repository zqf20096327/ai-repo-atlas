# Wassimyounes01/qwen38-uncensored

⭐ 498 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Wassimyounes01/qwen38-uncensored) · [官网](https://huggingface.co/unsloth/Qwen3.6-27B-GGUF/blob/main/Qwen3.6-27B-Q4_K_M.gguf) · 个人维护

**本地运行 Qwen3.8 27B 无限制权重的配置选择与安装工具**

围绕 abliterated 版 Qwen 3.8 27B GGUF 权重的本地部署辅助项目：内置硬件配置选择器（Mac/Windows 多档 profile）、量化文件大小对照表、Node 安装脚本（自动检测平台并选定量化版本与 Modelfile）以及小型聊天客户端。依赖 Ollama 运行模型，Apple Silicon 可选 MLX 后端。README 声明 profile 测试仅检查配置逻辑，不保证实际速度与内存余量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按平台/RAM/后端（Metal/CUDA）给出量化档位建议的硬件 profile 选择器
- node bin/install.cjs 自动检测平台并拉取对应量化权重
- 可选 MLX 后端用于 Apple Silicon
- 8 种量化档位（Q3_K_M 至 Q8_0）大小与适用场景对照表

## 适用场景

- 在 Mac 或 Windows 上选择合适的本地 Qwen 量化文件再下载
- 用安装脚本一键拉取 abliterated 权重并经 Ollama 运行
- 在 Apple Silicon 上切换 MLX 后端进行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Use this project to inspect local Qwen model setup options before choosing a download. It includes a hardware select
> L82: node bin/install.cjs
> L84: ollama run --think=false qwen3.8:27b-uncensored

## 星数曲线

```mermaid
xychart-beta
    title "Wassimyounes01/qwen38-uncensored 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 464 --> 501
    line [467, 468, 469, 470, 473, 474, 476, 477, 479, 480, 479, 480, 481, 484, 485, 488, 489, 490, 491, 493, 498, 498]
```

2026-12-02 467 → 2027-01-01 498（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1623918785dc` · [字段定义](../../DATASET.md)*
