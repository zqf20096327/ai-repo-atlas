# simplexai-labs/PolyStrata

⭐ 3,129 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/simplexai-labs/PolyStrata) · [官网](https://heylinger.com/docs/models/polystrata) · 个人维护 · 中文 README

**在个人电脑上一键运行大型开源 LLM 的本地推理服务**

PolyStrata 在普通 PC 上运行十四个开源大模型，通过两个引擎：Qwen3.8-Flash-Next 使用 Strata 项目的引擎，其余十三个使用为其自写的引擎。支持 Windows 与 Linux（部分模型 macOS Metal），提供一键安装，在 localhost 暴露 OpenAI/Anthropic 兼容 API，可接入 Claude Code 等编码代理。运行时可在已安装模型间切换；带基准测试命令与 llama.cpp 的对比数据；多数模型需 NVIDIA 显卡，RAM/显存随模型文件大小而定，部分大文件主体驻留 RAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装（Windows/Linux），localhost 提供 OpenAI/Anthropic 兼容 API
- 两个引擎运行十四个模型，运行时可切换已安装模型
- 支持 llama.cpp 之外的量化格式（Unsloth Dynamic GGUF、ISTA-DASLab GSQ-RCO 等）
- 内置 benchmark 命令与专家缓存 RAM 控制（--ram-experts-mib/--lock-experts）

## 适用场景

- 在没有服务器的个人电脑上本地运行大模型对话与写代码
- 为 Claude Code 等编码代理提供本地模型后端
- 在 8 GB 显存笔记本上运行 30B 级 MoE 模型
- 用自带 benchmark 在自己显卡上测量推理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Run large AI models on your own PC
> L18: PolyStrata runs large AI models on a normal PC, models that usually need a server. They chat, write code and work
> L26: The other thirteen run on an engine written for PolyStrata, with one NVIDIA card or two: on Linux, and all but GLM 

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/PolyStrata 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1377 --> 3288
    line [1536, 1584, 1633, 1688, 1726, 1783, 1853, 1894, 1977, 2065, 2134, 2262, 2405, 2455, 2520, 2583, 2635, 2706, 2743, 2808, 2874, 2924, 2977, 3024, 3060, 3088, 3129]
```

2026-11-26 1,536 → 2026-12-25 3,129（+1,593）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `94259be81718` · [字段定义](../../DATASET.md)*
