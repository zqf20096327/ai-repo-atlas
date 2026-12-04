# cvarley/Nev

⭐ 3 · C# · MIT · 推送 2026-11-29 · [GitHub](https://github.com/cvarley/Nev) · [官网](https://www.nev-ai.com/) · 个人维护

**给 .NET/C# 开发者的本地语义决策引擎**

Nev 是面向 .NET 的开源语义决策引擎，在本地 CPU 上运行，受 TypeSafe AI 的 Jev 模型启发但独立实现。通过 NuGet 安装 Nev.Core 后以 DecisionModel 处理两类问题：返回是/否概率的 Noul 问题（如情感分析）和多选题式问题（如客户邮件路由到部门），支持将问题预编译为 token 快照以复用。首次构建需联网下载 402 MB 的默认模型数据文件。代码 MIT 许可，模型文件 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 CPU 运行，无需云端服务
- Noul 问题输出是/否概率与布尔值
- 选择题式结构化决策（如邮件分派部门）
- 问题 Compile() 预编译复用以提升效率

## 适用场景

- 对语句做是/否情感概率判断
- 把客户邮件按内容路由到正确部门
- 在 .NET 应用中嵌入本地推理决策能力

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: ## Nev - A semantic decision engine for .NET
> L30: ## Example 1 - A Yes/No Probability ("Noul") question - Sentiment Analysis
> L83: Compiled questions are snapshots tied to the `DecisionModel` that compiled them. The model still processes each new

## 星数曲线

```mermaid
xychart-beta
    title "cvarley/Nev 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `997070e00bfa` · [字段定义](../../DATASET.md)*
