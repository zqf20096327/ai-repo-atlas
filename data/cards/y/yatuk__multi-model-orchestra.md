# yatuk/multi-model-orchestra

⭐ 79 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yatuk/multi-model-orchestra) · 个人维护 · 中文 README

**把编码任务在多个模型间路由分配并强制校验结果的技能集**

面向 Claude Code（及任何读取 SKILL.md 的宿主）的技能集：由一个主导模型（conductor）规划、写任务简报并审查，其他模型的 lane 执行编码工作；按难度把任务路由到能通过检查的最便宜档位，执行统一走 mmo-run（硬状态码、超时、仅在 git worktree 内写入），结果需通过 mmo-check 全量 diff 审查。附带盲评 council、无人值守 otomode 与 lane 基准测试。依赖 bash、git、timeout、Python 3，Windows 需 Git Bash。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 runner mmo-run：硬状态码、每次调用超时、仅 git worktree 写入
- 按难度路由到能通过检查的最便宜档位，失败才升档
- mmo-check 全量 diff 审查与盲评 council
- 约 32 条 lane：各 agent CLI 加 OpenAI 兼容 API lane

## 适用场景

- 把 bug 修复交给较便宜的模型并自动校验 diff
- 合并前向 GPT 请求对迁移方案的二次意见
- 用 council 对架构决策做多模型盲评
- otomode 无人值守批量执行带测试检查的任务

## 场景标签

`编码 Agent` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L22: Skills for Claude Code (or anything that reads <code>SKILL.md</code> files) that hand work to Claude Opus, Sonnet a
> L27:  Runs on bash, Git Bash on Windows
> L43:  <code>mmo-run</code> is the one runner for every lane, with hard status codes and a timeout on every call. Writing

## 星数曲线

```mermaid
xychart-beta
    title "yatuk/multi-model-orchestra 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 22 --> 84
    line [27, 43, 48, 55, 59, 60, 63, 64, 66, 68, 69, 70, 74, 77, 78, 79, 79]
```

2026-11-22 27 → 2026-12-20 79（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bde08723a047` · [字段定义](../../DATASET.md)*
