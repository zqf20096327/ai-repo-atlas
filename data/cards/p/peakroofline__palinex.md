# peakroofline/palinex

⭐ 5 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/peakroofline/palinex) · 个人维护

**汇总本地编码 agent 会话日志的工具：统计用量成本并生成接续简报**

单个 Rust 二进制，包含原生应用与命令行。它读取本机磁盘上 10 种编码 agent 的会话日志（JSONL/SQLite），归并为一个本地数据库，提供按 agent、模型、项目、日的 token 与估算成本统计，重复问题诊断（Doctor），跨会话检索（recall），以及为下一会话生成项目简报（handoffs），agent 可通过 MCP 获取。还支持用同一组任务测试不同模型，以隐藏单元检查判定结果。定价来自 LiteLLM 价格表，结果为估算值；以 MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一读取 10 种编码 agent 的本地日志并支持全文检索
- 按请求去重统计 token 与估算成本（含子 agent 与续会话）
- MCP 两个工具 palinex_context 与 palinex_recall 供 agent 调用
- 同任务对比测试模型，隐藏单元检查判定通过率与耗时

## 适用场景

- 统计我与多个编码 agent 会话的 token 花费和时长
- 换会话或换模型时给下一个 agent 一份项目进展简报
- 在我的真实任务上对比不同模型在同样任务上的表现
- 找出历史会话中反复出现的构建或修复问题

## 场景标签

`数据分析` `模型评测` `LLM 可观测性` · 领域:效率与自动化

## 证据(README 行号)

> L11: Your coding agents write a log of each session to your disk. The log has the model, the tokens, the commands that w
> L17: - **One history for all agents.** Sessions from 10 coding agents are in one place. One search covers projects, sess
> L94: The agent gets two tools. `palinex_context` gives project context at the start of a task. `palinex_recall` finds a 

## 星数曲线

```mermaid
xychart-beta
    title "peakroofline/palinex 星数(近 3 点)"
    x-axis ["2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-28 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fd475de7acbe` · [字段定义](../../DATASET.md)*
