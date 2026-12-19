# 913688905/Qwen4-8G-32G-Six-Modes

⭐ 53 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/913688905/Qwen4-8G-32G-Six-Modes) · 个人维护 · 中文 README

**低显存笔电部署 Qwen4-35B-A3B 的六套实测配置包**

为 RTX 5060 Laptop 8GB + 32GB DDR5 机器提供的 Qwen4-35B-A3B（MoE）部署配置集合，含 Strata 与 Basalt 两个推理引擎的六套（加一档 512K）模式 profile，覆盖日常多任务、极限速度、1M 上下文与 4-bit 对话场景。附 PowerShell/Python 模式切换器（启动前检查空闲内存）、评测脚本、题库与实测 JSON 数据。数字来自单一测试平台，README 声明仅为复现目标，Basalt 模式仅限 RTX 50 系列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6+1 套模式 profile 一键切换，含启动前空闲 RAM/VRAM 预警
- Strata 引擎兼容 RTX 20–50，Basalt（NVFP4）仅限 Blackwell sm_120+
- 附 30 题硬核题库、1M 上下文探针等评测脚本与原始跑分数据
- 含零依赖 Python MCP Server 与面向 AI Agent 的 AGENTS.md 协议

## 适用场景

- 在 8GB 显存笔电上本地运行 Qwen4-35B-A3B
- 按任务场景（多任务/长文/对话）切换不同量化与上下文配置
- 复现或在自己的硬件上重新调参并回传跑分数据
- 通过 MCP Server 让 AI Agent 调用本地模型

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L22: This repo ships six tested deployment profiles for serving **Qwen4-35B-A3B** (MoE, 35B total / ~3B active) on an **
> L31: Everything is reproducible: `REPRODUCE.md` covers model acquisition, exact CLI flags, and the benchmark harness. Pr
> L149: ## 🚀 快速上手（切换器 & 路径配置）

## 星数曲线

```mermaid
xychart-beta
    title "913688905/Qwen4-8G-32G-Six-Modes 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11 --> 54
    line [14, 23, 29, 30, 31, 42, 43, 46, 51]
```

2026-12-10 14 → 2026-12-19 51（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a06df50e340b` · [字段定义](../../DATASET.md)*
