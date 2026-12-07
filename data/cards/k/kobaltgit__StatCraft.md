# kobaltgit/StatCraft

⭐ 71 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/kobaltgit/StatCraft) · [官网](https://statcraft-mu.vercel.app/) · 组织维护

**给研究人员/统计学者：Safe Rust 编写的 SPSS 风格统计分析软件**

以 100% Safe Rust 实现的统计分析包，提供 GUI（数据视图/变量视图/SPSS 风格输出视图）与无头 CLI 两种形态，支持描述统计、频率、三类 T 检验与单因素 ANOVA 等过程，命令可序列化为 SPSS 语法（.sps）并支持撤销/重做与无头脚本化。数学引擎为清洁室实现，以 SciPy 黄金基准测试验证（Δ<10⁻⁶），README 明确声明非 IBM SPSS 的商用替代品、不用于临床诊断或法律合规决策。通过本地 IPC socket（端口 18493）提供 MCP 集成，外部 AI agent 可经桥接查询元数据、下发原子命令并取回计算结果，计算由 Rust 引擎确定性执行，数据保留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 100% Safe Rust 的零 panic 契约：禁用 unwrap/expect/panic!/unsafe，错误经类型化 Result 传播
- MCP 桥接（stdio 或本地 IPC 端口 18493）让外部 AI agent 查询数据并执行确定性统计计算
- 清洁室实现 + SciPy 黄金基准自动化测试（Δ<10⁻⁶），算法源自公开论文与 GNU PSPP 规范
- 命令原子化：支持非破坏性 Undo/Redo、序列化为 SPSS 语法、无头脚本执行

## 适用场景

- 用自然语言让 AI agent 代为执行 T 检验、ANOVA 等统计流程并取回结果表
- 教学或研究中需要一个不崩溃、可撤销操作的交互式统计分析工作台
- 以无头 CLI 批量运行 .sps 语法脚本做可复现分析
- 将 SPSS 风格的输出表以 TSV 粘贴进 Excel 做后续报告

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L30: **StatCraft** is an experimental alternative for statistical data analysis built in **100% pure Safe Rust**. Develo
> L95: StatCraft features native **Model Context Protocol (MCP)** integration and a local IPC socket (port 18493) for bidi
> L101: StatCraft Bridge allows researchers to connect external AI agents directly to the local analytical engine. Instead

## 星数曲线

```mermaid
xychart-beta
    title "kobaltgit/StatCraft 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 23 --> 75
    line [27, 44, 48, 50, 51, 52, 53, 52, 53, 55, 57, 60, 63, 66, 67, 68, 70, 71, 71]
```

2026-11-08 27 → 2026-12-07 71（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `41b697c7e498` · [字段定义](../../DATASET.md)*
