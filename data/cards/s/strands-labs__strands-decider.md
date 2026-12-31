# strands-labs/strands-decider

⭐ 1,406 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/strands-labs/strands-decider) · [官网](https://strandsagents.com/docs/labs/) · 组织维护

**供 agent 工作流调用的小型快速决策模型**

面向用 Strands Agents SDK 构建 agent 工作流的开发者的决策模型库：在选项间选择、按量表打分、回答是否问题，每次输出带校准置信度。v2 提供 5 个基于 Gemma 4 的模型（E2B 至 31B），token readout 头使新增类别无需重训练，一次前向传播不生成文本。v1 基于 Qwen3.5/Gemma 4。通过 pip 安装，CLI 或 HTTP 服务两种使用方式，支持 CUDA/MPS/CPU/MLX 设备与图像输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类问题：choice/noul/score，每次决策带校准置信度
- 一次前向传播生成答案，无文本生成
- 选项来自请求，新增类别无需重训练
- v2 模型读取 32,768-token 上下文并支持图像输入

## 适用场景

- agent 工作流中快速路由请求到对应团队
- 对文本情感/紧急度等做量表打分
- 低置信度时转人工确认的决策兜底

## 场景标签



## 证据(README 行号)

> L11:  A small, fast decision model for agentic AI.
> L26: Strands decider is one of a new class of **decision models**, or "system one" models. Unlike an
> L32: agentic workflows built with the Strands Agents SDK.

## 星数曲线

```mermaid
xychart-beta
    title "strands-labs/strands-decider 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1309 --> 1414
    line [1317, 1324, 1332, 1335, 1339, 1347, 1355, 1357, 1363, 1366, 1367, 1373, 1375, 1381, 1382, 1383, 1384, 1387, 1390, 1397, 1403, 1404, 1405, 1406]
```

2026-12-02 1,317 → 2026-12-31 1,406（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `94e0020796fd` · [字段定义](../../DATASET.md)*
