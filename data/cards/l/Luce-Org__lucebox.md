# Luce-Org/lucebox

⭐ 3,070 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Luce-Org/lucebox) · [官网](https://www.lucebox.com) · 组织维护

**面向消费级 GPU（AMD 双芯/NVIDIA）的本地 LLM 推理引擎**

Lucebox 是开源推理引擎，为 AMD Radeon AI PRO R9700 与 Ryzen AI MAX+（单独或同机协同）以及 CUDA 构建（Volta 起的 NVIDIA 卡）提供本地推理。机制包括投机解码（DFlash2/MTP/DSpark）、双芯片分工（R9700 承担注意力与 KV cache，iGPU 承载专家层）、paged attention 与 continuous batching、PFlash 长提示压缩、KVFlash 内存分页。服务器提供 OpenAI 与 Anthropic 兼容 API。需 Linux 且 ROCm 7.2+，从源码 cmake 编译或使用预构建 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双芯片协同：R9700 跑注意力/KV cache，iGPU 装路由专家
- 每个模型支持投机解码与按检测到 GPU 自动选择的启动 profile
- OpenAI Chat Completions/Responses 与 Anthropic Messages API，编码 agent 可直连
- 提供 ROCm/CUDA 预构建 Docker 镜像

## 适用场景

- 在 R9700 与 Ryzen AI MAX+ 双芯机器上本地运行 27B–35B 级模型
- 为 Claude Code、Codex 等编码 agent 提供本地推理后端
- 同一服务器服务多名用户的本地部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Lucebox is an open-source inference engine for AMD's R9700 and Ryzen AI MAX+, on their own or together in one machi
> L79: ## Quick start

## 星数曲线

```mermaid
xychart-beta
    title "Luce-Org/lucebox 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3010 --> 3071
    line [3015, 3016, 3018, 3023, 3024, 3030, 3034, 3038, 3039, 3041, 3042, 3044, 3043, 3044, 3047, 3051, 3057, 3059, 3061, 3062, 3064, 3066]
```

2026-11-18 3,015 → 2026-12-17 3,066（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e0188482f96f` · [字段定义](../../DATASET.md)*
