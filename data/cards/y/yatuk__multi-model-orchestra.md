# yatuk/multi-model-orchestra

⭐ 68 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/yatuk/multi-model-orchestra) · 个人维护 · 中文 README

**为 Claude Code 用户提供多模型分工路由的 agent 技能集**

一组以 SKILL.md 形式安装到 Claude Code（或其他读取 SKILL.md 的环境）的技能：由一个主编排模型规划、撰写任务简报并审查，把编码工作分发给 Claude、GPT、Kimi、DeepSeek 等 32 条模型通道（agent CLI 或 API）。核心机制包括按难度与校验结果逐级路由、所有写入仅限 git worktree、硬性状态码与超时、以及盲评 council。安装需 bash、git、timeout 与 Python 3，Windows 用 Git Bash；MIT 许可。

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

- 32 条模型通道，统一 runner（mmo-run）带硬性状态码与超时
- 写入仅发生在含当前分支的 git worktree，不触碰主 checkout
- mmo-check 由编排模型读取完整 diff 做检查，盲评 council 处理判断类决策
- mmo-preflight 不调用模型，仅探测本机可用通道

## 适用场景

- 把修 bug、迁移、批量标注等任务分给更便宜的模型并经校验后采纳
- 合并前让 GPT 对方案给出第二意见
- 通过 otomode 在无人值守下连续执行带检查的任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L22: Skills for Claude Code (or anything that reads <code>SKILL.md</code> files) that hand work to Claude Opus, Sonnet a
> L26:  32 lanes: agent CLIs and APIs

## 星数曲线

```mermaid
xychart-beta
    title "yatuk/multi-model-orchestra 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 23 --> 72
    line [27, 43, 48, 55, 59, 60, 63, 64, 66, 68]
```

2026-11-22 27 → 2026-12-06 68（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4d6b64e4896a` · [字段定义](../../DATASET.md)*
