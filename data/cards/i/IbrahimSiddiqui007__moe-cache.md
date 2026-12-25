# IbrahimSiddiqui007/moe-cache

⭐ 24 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/IbrahimSiddiqui007/moe-cache) · 个人维护

**在普通 PC 上用 SSD 流式运行超内存 MoE 大模型的 llama.cpp 插件**

作为 llama.cpp `llama-server` 的插件运行：将模型实际使用的专家保留在 RAM，其余权重从 SSD 读取，从而在 32 GB 内存 + SSD 的普通 PC 上运行 60-120 GB 的 MoE 模型（llama.cpp 原生方式由操作系统反复换页）。启动器在启动时测量 RAM/GPU/磁盘并规划放置、上下文与批次。捆绑官方源码构建的 llama.cpp 加小补丁集，无 fork；也支持官方构建。提供聊天页、OpenAI 兼容 API 与编码 agent 接入。MIT 许可，无遥测。Mac 不支持；SSD 为推荐条件，非 SSD 硬盘不推荐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家缓存机制：热专家驻留 RAM、其余从 SSD 读取，跑超内存 MoE 模型
- 启动器测量本机 RAM/GPU/磁盘并输出放置与参数规划（--dry-run 可查看）
- 捆绑 llama.cpp b12969 加补丁集，非 fork，也可配合官方构建使用
- 提供 OpenAI 兼容 API、聊天页与编码 agent（Codex CLI 等）接入指南

## 适用场景

- 在一台 32 GB 内存的普通 PC 上运行 76 GB 级别的 MoE 模型文件
- 本地长上下文（64k-128k）推理与对话
- 为本机编码 agent 提供本地模型后端
- AMD/Intel/NVIDIA 显卡可选的低显存环境部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L43: - **A plugin for llama.cpp's `llama-server`.** MoE models use only a few experts per token. When the file is bigger
> L45: - **A launcher that plans from your machine**: it measures RAM, GPU and disk at start, picks the placement, context
> L49: - **Chat page, OpenAI-compatible API, coding agents.** Windows 11 and Linux. Free (MIT), no account, no telemetry (

## 星数曲线

```mermaid
xychart-beta
    title "IbrahimSiddiqui007/moe-cache 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-25"]
    y-axis "stars" 21 --> 25
    line [22, 23, 22, 23, 24, 24]
```

2026-11-26 22 → 2026-12-25 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9575e56bb549` · [字段定义](../../DATASET.md)*
