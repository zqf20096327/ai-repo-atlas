# simplexai-labs/PolyStrata

⭐ 2,134 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/simplexai-labs/PolyStrata) · [官网](https://heylinger.com/docs/models/polystrata) · 个人维护

**在普通 PC 上一键运行多个大模型的本地推理服务器**

PolyStrata 是面向 Windows/Linux 的本地 LLM 运行器，含两个推理引擎：Strata 引擎跑 Qwen3.8-Flash-Next 与 Hy4-Flash，自研引擎跑 GLM 5.3 Flash、DeepSeek V4 Flash、LFM2.5、Qwen3.6 等 13 个 MoE 模型（多为实验性）。服务器运行中可切换已装模型，在 localhost 暴露 OpenAI/Anthropic API 供应用与编码 agent 调用。各模型有明确的显卡 VRAM、RAM、磁盘与系统要求表；Windows 与 Linux 提供一键安装。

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

- 两个引擎共运行 14 个模型，服务器运行中可切换
- 在 localhost 提供 OpenAI/Anthropic 兼容 API
- 详细的各模型显卡/RAM/磁盘/系统要求表
- 内置 benchmark 命令可在本机测量 tokens/s

## 适用场景

- 在没有服务器的家用 PC 上运行大模型对话与代码生成
- 为 Claude Code 等编码 agent 提供本地模型后端
- 数据不出本机的私有部署推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: PolyStrata runs large AI models on a normal PC, models that usually need a server. They chat, write code and work
> L21: It runs fourteen models, on two engines:
> L26: The other thirteen run on an engine written for PolyStrata, with one NVIDIA card or two: on Linux, and all but GLM 

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/PolyStrata 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 805 --> 2254
    line [925, 978, 993, 1005, 1025, 1035, 1071, 1121, 1154, 1175, 1214, 1303, 1333, 1372, 1448, 1536, 1584, 1633, 1688, 1726, 1783, 1853, 1894, 1977, 2065, 2134, 2134]
```

2026-11-08 925 → 2026-12-08 2,134（+1,209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bc46c1935bd3` · [字段定义](../../DATASET.md)*
