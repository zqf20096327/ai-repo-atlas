# sshah03/recalc

⭐ 81 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/sshah03/recalc) · 个人维护

**让 AI agent 协作填表的电子表格：每格可存值、公式、命令或 agent**

一款本地运行的桌面电子表格应用，每个单元格可存放数值、公式、终端命令、动作或一个 Claude Code/Codex agent 实例；agent 通过 MCP 服务器理解棋盘并实时写入结果，公式与测试单元格可自动复核 agent 输出并标红，提供 Needs You 待办列表、Driver 代管 agent、文档批量问答（答案带原文引用）、.xlsx 导入导出等功能。macOS 支持 Apple silicon/Intel，Linux 为实验性 AppImage，无账号无服务器，数据存本地文件夹。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单元格四类形态：值、公式、终端命令、AI agent（@claude/@codex/@pi）
- 测试/公式单元格自动复核 agent 结论，失败即标红并阻止完成
- 文档批量问答：每个答案链接到原文出处并高亮引文
- 通过 MCP 服务器让外部 Claude Code 操作棋盘

## 适用场景

- 给编码 agent 的'done'加一道自动测试复核
- 对上百份合同/文档批量提问并核对引用出处
- 多 agent 并行跑批，一屏追踪各自进展
- 从现有 Excel 表出发补一列 AI 回答再导回

## 场景标签

`多智能体` `编码 Agent` `模型评测` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A spreadsheet as your harness of harnesses, where every cell can be used as its own terminal.
> L25: In its current form, recalc gives you and your agents one shared grid. Every cell can hold a number, a formula, a t

## 星数曲线

```mermaid
xychart-beta
    title "sshah03/recalc 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-12", "2026-12-24"]
    y-axis "stars" 79 --> 82
    line [80, 81, 80, 81, 81]
```

2026-11-25 80 → 2026-12-24 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `59d20fa7e0ae` · [字段定义](../../DATASET.md)*
