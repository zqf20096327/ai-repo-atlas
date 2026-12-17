# simplexai-labs/PolyStrata

⭐ 2,808 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/simplexai-labs/PolyStrata) · [官网](https://heylinger.com/docs/models/polystrata) · 个人维护

**在个人电脑上一键运行大型开源模型并提供本地 API**

PolyStrata 在普通 PC 上运行十四个开源大模型，分布在两个引擎上：Qwen3.8-Flash-Next 与 Hy4-Flash 运行在 Strata 项目引擎，其余十三个运行在为 PolyStrata 编写的引擎上，后者支持将 MoE 专家权重保留在 RAM/SSD 并按预算换页，提供 --ram-experts-mib 与 --lock-experts 等内存控制参数。安装器覆盖 Windows 与 Linux，服务端在 localhost 暴露 OpenAI/Anthropic API，可在运行中切换已安装模型，附带基准测试命令与各模型的显卡/RAM 要求表。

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

- 两个引擎运行十四个开源模型，可在运行中切换
- localhost 提供 OpenAI/Anthropic API 供应用与 coding agent 接入
- MoE 专家缓存的 RAM 预算与锁定机制（--ram-experts-mib/--lock-experts）
- 自带 benchmark 命令（polystrata.py benchmark）与逐模型测速表

## 适用场景

- 在没有服务器的家用 PC 上运行 35B 级别开源模型
- 给 Claude Code 等终端 coding agent 提供本地 API 后端
- 在 8 GB 显存笔记本上跑量化 MoE 模型
- 在本地复现与对比逐模型的 tokens/s 基准数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: PolyStrata runs large AI models on a normal PC, models that usually need a server. They chat, write code and work
> L21: It runs fourteen models, on two engines:
> L26: The other thirteen run on an engine written for PolyStrata, with one NVIDIA card or two: on Linux, and all but GLM 

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/PolyStrata 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 996 --> 2901
    line [1154, 1175, 1214, 1303, 1333, 1372, 1448, 1536, 1584, 1633, 1688, 1726, 1783, 1853, 1894, 1977, 2065, 2134, 2262, 2405, 2455, 2520, 2583, 2635, 2706, 2743]
```

2026-11-18 1,154 → 2026-12-17 2,743（+1,589）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `94b01d73c908` · [字段定义](../../DATASET.md)*
