# simplexai-labs/PolyStrata

⭐ 2,262 · C++ · MIT · 推送 2026-12-08 · [GitHub](https://github.com/simplexai-labs/PolyStrata) · [官网](https://heylinger.com/docs/models/polystrata) · 个人维护

**在自己 PC 上本地运行大型 AI 模型的推理服务器**

PolyStrata 在普通 PC 上运行通常需要服务器的 AI 模型，覆盖聊天、写代码和应用/编码 Agent 对接，数据不出本机。支持十四个模型，运行在两个引擎上：Qwen3.8-Flash-Next 与 Hy4-Flash 用 Strata 项目的引擎（NVIDIA/AMD 12 GB 以上显卡），其余十三个用专为 PolyStrata 编写的引擎（ Experimental，Linux 为主，多数也支持 Windows）。Windows 与 Linux 提供一键安装，在 localhost 提供 OpenAI/Anthropic API，服务器运行中可切换已安装模型。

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

- 两个引擎运行十四个模型，服务器运行中可切换模型
- localhost 提供 OpenAI/Anthropic 兼容 API
- 一键安装（Windows/Linux）
- 内置基准测试命令与专家显存/内存占用调节参数

## 适用场景

- 在无服务器的个人电脑上运行大模型聊天与代码生成
- 为本地的编码 Agent（如 Claude Code）提供 API 后端
- 在 8 GB 显存的笔记本上按量化规格运行较小模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: PolyStrata runs large AI models on a normal PC, models that usually need a server. They chat, write code and work
> L21: It runs fourteen models, on two engines:
> L24:  12 GB or more, on Windows or Linux. It also reads pictures. Its engine is the Strata project's, unchanged.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `951ff1d35fe1` · [字段定义](../../DATASET.md)*
