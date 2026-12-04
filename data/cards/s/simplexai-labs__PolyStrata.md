# simplexai-labs/PolyStrata

⭐ 1,894 · C++ · MIT · 推送 2026-12-02 · [GitHub](https://github.com/simplexai-labs/PolyStrata) · [官网](https://heylinger.com/docs/models/polystrata) · 个人维护 · 中文 README

**在本地 PC 上一键运行大型 AI 模型并提供本地 API 服务**

PolyStrata 在普通 PC 上运行大型语言模型，提供 Windows 与 Linux 的一键安装，并在 localhost 暴露 OpenAI/Anthropic 兼容 API，供聊天、写代码及应用与编码 agent 调用，数据不离开本机。共运行十四个模型、分属两个引擎：Qwen3.8-Flash-Next 与 Hy4-Flash 使用 Strata 项目的引擎，其余十三个由 PolyStrata 自研引擎承载，支持运行中切换已安装模型；README 给出各模型在 8 GB 显卡笔记本与 RTX 4090 D 上的读写速度表、内存占用调优参数（--ram-experts-mib、--lock-experts）与硬件需求表。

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

- 一键安装（Windows/Linux），localhost 提供 OpenAI/Anthropic API
- 两个引擎运行十四个模型，服务运行中可切换模型
- 专家缓存的 RAM 占用调优参数（--ram-experts-mib / --lock-experts）
- 自带 benchmark 命令，可在本机测量各模型的读写速度

## 适用场景

- 在没有服务器的本地 PC 上运行大模型聊天与写代码
- 给本地编码 agent（如 Claude Code）提供 API 后端
- 在 8 GB 显存笔记本上跑量化模型
- 按显存/内存配置选择并测量合适的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: PolyStrata runs large AI models on a normal PC, models that usually need a server. They chat, write code and work
> L21: It runs fourteen models, on two engines:
> L58: The server can change between installed models while it runs (how).

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/PolyStrata 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 829 --> 1990
    line [925, 978, 993, 1005, 1025, 1035, 1071, 1121, 1154, 1175, 1214, 1303, 1333, 1372, 1448, 1536, 1584, 1633, 1688, 1726, 1783, 1853, 1894]
```

2026-11-08 925 → 2026-12-04 1,894（+969）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ec34de2ea241` · [字段定义](../../DATASET.md)*
