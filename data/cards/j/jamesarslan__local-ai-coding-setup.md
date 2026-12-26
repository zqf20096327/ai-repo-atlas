# jamesarslan/local-ai-coding-setup

⭐ 22 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/jamesarslan/local-ai-coding-setup) · [官网](https://github.com/jamesarslan/pi20-bench) · 个人维护

**单卡 RTX 5090 本地编码模型与评测配置指南**

个人维护的本地 AI 编码实验仓库：在同一块 RTX 5090 上对五个模型家族（Inkling-2-Mini、Qwen4 Pi-Agent、Muse-Glimmer、Sabi、NemoChonk 等）进行 488 项测试，记录各模型在 BFCL v3、Pi20、SWE-bench Pro V2 HARD-51 基准上的成对结果。提供固定的 DUNNO 引擎与 llama.cpp 配方、Pi/OMP 客户端接入、权重校验脚本（verify.py）、适配器下载与 Docker 复现环境说明。代码与笔记以 MITNC-1.0 许可发布，模型权重与基准数据由第三方保留各自条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个模型家族在同一 RTX 5090 上的 488 项本地评测
- HARD-51 上 Inkling-2-Mini-Derisked 达成 40/51 复现步骤与离线报告
- Qwen4 Pi-Agent v5.0 适配器：BFCL v3 错误数 443→203
- 固定版本与 SHA-256 校验的权重合并流程

## 适用场景

- 在没有云端 API 的单卡环境下搭建本地编码 agent
- 复现 SWE-bench HARD-51 本地推理结果
- 对比不同 LoRA 适配器在工具调用基准上的表现
- 用 Pi 或 OMP 连接本地推理端点写代码

## 场景标签

`编码 Agent` `模型评测` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L9: ## Choose a recipe
> L38: ## Inkling on SWE-bench Pro V2 HARD-51

## 星数曲线

```mermaid
xychart-beta
    title "jamesarslan/local-ai-coding-setup 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-27 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `98be75502bba` · [字段定义](../../DATASET.md)*
