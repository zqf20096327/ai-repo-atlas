# kobaltgit/StatCraft

⭐ 71 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/kobaltgit/StatCraft) · [官网](https://statcraft-mu.vercel.app/) · 组织维护

**纯 Safe Rust 编写的统计分析软件，供研究者用 MCP 接入 AI**

用 100% Safe Rust 实现的统计分析软件，提供 SPSS 风格的图形界面：变量元数据字典、描述统计与 t 检验、单因素 ANOVA 等程序，以及带透视表的输出查看器与 SPSS 语法日志。核心机制包括零 panic 契约（禁用 unwrap/unsafe）、列式内存结构与可逆 Undo/Redo 命令、以 SciPy 为黄金基准的自动化验证（Δ<10⁻⁶）。通过 MCP 桥与本地 IPC 端口支持外部 AI 代理以自然语言驱动分析；README 明确声明为开放科学实验，不构成商业替代品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 100% Safe Rust 与零 panic 契约，错误经 Result<StatError> 传播
- SciPy 黄金基准自动测试，差异 <10⁻⁶
- MCP 桥接（本地 IPC 端口 18493）支持 Claude/ChatGPT/Ollama 等驱动分析
- SPSS 风格输出查看器与 TSV 剪贴板导出，支持英/俄双语切换

## 适用场景

- 用自然语言让 AI 代理对已加载数据集执行 t 检验等分析
- 在无 AI 环境下完成描述统计与方差分析
- 将 SPSS 风格表格复制进 Excel 做报告
- 校验既有统计结果并与 SPSS/R/Stata 对比差异

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L27: **StatCraft** is an experimental alternative for statistical data analysis built in **100% pure Safe Rust**. Develo
> L92: StatCraft features native **Model Context Protocol (MCP)** integration and a local IPC socket (port 18493) for bidi
> L110:  Large Language Models frequently hallucinate or approximate numbers when aggregating raw data or estimating test 

## 星数曲线

```mermaid
xychart-beta
    title "kobaltgit/StatCraft 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 23 --> 75
    line [27, 44, 48, 50, 51, 52, 53, 52, 53, 55, 57, 60, 63, 66, 67, 68, 70, 71, 71]
```

2026-11-08 27 → 2026-12-06 71（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `226f16ce46e5` · [字段定义](../../DATASET.md)*
