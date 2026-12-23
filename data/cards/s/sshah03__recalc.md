# sshah03/recalc

⭐ 81 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sshah03/recalc) · 个人维护

**让 AI agent 共享操作的电子表格：单元格可存值、公式、命令或 agent**

recalc 是一个本地运行的桌面电子表格应用，每个单元格可容纳数值、公式、终端命令、动作或一个 Claude Code/Codex/pi agent。agent 通过 MCP 服务器理解棋盘结构并把结果写入单元格；公式与命令单元格可自动校验 agent 的输出并标红错误；提供 Needs You 队列、Driver 自动布置棋盘、.xlsx 导入导出、答案引用溯源与锁定、成本预算上限等机制。无账号无服务器，棋盘以本地文件夹保存。处于早期 beta，仅支持 macOS（Linux 实验性），未支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单元格四种类型：值、公式、终端命令、AI agent（@claude/@codex/@pi）
- agent 经 MCP 服务器读写棋盘，测试单元格自动校验 agent 的 done
- 答案带原文引用定位，审核后锁定，可导出回 Excel
- 本地运行，无账号无服务器，可接本地模型处理私密文档

## 适用场景

- 用测试单元格自动复核 coding agent 声称完成的工作
- 对成批文档逐格提问并核对带引用的回答
- 从已有 .xlsx 表格出发让 agent 补充答案再导回 Excel
- 同屏并行管理多个 agent 的任务进度

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L25: In its current form, recalc gives you and your agents one shared grid. Every cell can hold a number, a formula, a t
> L97: 2. **Make sure you have an agent.** recalc runs the agents you already use. Install Claude Code, Codex or pi (exper

## 星数曲线

```mermaid
xychart-beta
    title "sshah03/recalc 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-09", "2026-12-12", "2026-12-23"]
    y-axis "stars" 78 --> 82
    line [79, 80, 81, 80, 81, 81]
```

2026-11-24 79 → 2026-12-23 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `93b15048df3b` · [字段定义](../../DATASET.md)*
