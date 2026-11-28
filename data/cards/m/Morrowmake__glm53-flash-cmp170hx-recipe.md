# Morrowmake/glm53-flash-cmp170hx-recipe

⭐ 95 · Python · MIT · 推送 2026-10-26 · [GitHub](https://github.com/Morrowmake/glm53-flash-cmp170hx-recipe) · 个人维护

**在4张CMP 170HX显卡上以vLLM部署GLM-5.3-Flash的容器化方案**

一个部署配方仓库：将GLM-5.3-Flash（320B参数MoE、W4A16量化、262K上下文）运行在四张NVIDIA CMP 170HX显卡上，通过OpenAI兼容API对外提供服务，支持工具调用、推理输出与图像/视频输入。因CMP 170HX为Ampere架构（sm_80），上游vLLM的稀疏注意力路径不可用，仓库维护了一个vLLM fork补充Ampere内核。仅以容器镜像方式运行，提供TP4/PP4两种布局切换（LAYOUT环境变量），支持DFlash2投机解码。要求4×64 GiB显存、NVIDIA驱动580+、Docker与NVIDIA Container Toolkit，约180 GiB磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键脚本或Docker Compose完成拉镜像、下载模型、启动并等待/health
- TP4面向PCIe x16链路、PP4面向x4链路的双布局切换
- 基于vLLM fork的Ampere内核补丁与P2P自动启用/禁用机制
- 含HumanEval/GSM8K与吞吐量测量的性能基准表

## 适用场景

- 在CMP 170HX矿卡上本地运行GLM-5.3-Flash推理服务
- 为本地LLM提供OpenAI兼容API供任意客户端调用
- 根据PCIe链路宽度选择张量并行或流水线并行布局

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: This repository installs and runs **GLM-5.3-Flash** on **four NVIDIA CMP 170HX
> L26: patches on making it fast and making it repeatable. It runs only as a container
> L27: image, so the engine and its Python environment stay out of your system.

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/glm53-flash-cmp170hx-recipe 星数(近 11 点)"
    x-axis ["2026-10-26", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-28"]
    y-axis "stars" 84 --> 96
    line [85, 87, 85, 89, 90, 91, 92, 93, 94, 95, 95]
```

2026-10-26 85 → 2026-11-28 95（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b7f2c33c3fb4` · [字段定义](../../DATASET.md)*
