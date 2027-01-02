# ItzYourHacker/no-slop

⭐ 10 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ItzYourHacker/no-slop) · 个人维护

**给 AI 编程 agent 装的规则技能：压缩回复、限制改动范围**

以单个纯文本规则文件（SKILL.md）形式分发的 agent 技能，用于约束编程 agent 的输出行为：缩短回复长度、只做用户明确要求的改动、要求展示测试证据、未经确认不提交/推送/部署。通过 npx 安装器分发到 Claude Code、Codex、Cursor 等多个 agent 的技能目录，也可作为 Claude Code 插件安装或手动复制。自带一个 120 次运行的基准脚本（在 Claude Code 上执行）。README 声明基准仅覆盖单一模型，技能在其他 agent 中的效果未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个纯文本规则文件，规则可数分钟读完（skills/no-slop/SKILL.md）
- npx 安装器支持 9 个已验证 agent，另列支持 Zed、Roo、Kiro、Trae 等
- 内置可复现基准脚本：8 个任务 × 3 次 × 4 种设置共 120 次运行
- 提供 update/remove 子命令及手动复制安装路径

## 适用场景

- 让编程 agent 回复更短、只改我要求改的代码
- 要求 agent 在报告完成前先跑测试并说明验证情况
- 按任务开启或关闭的输出风格约束（如 'keep it short' 触发）

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One short skill for Claude Code, Codex, Antigravity, Cursor, Gemini CLI and other AI coding agents.
> L23: **AI slop** is everything your agent adds that you didn't ask for: long recaps, surprise refactors, extra buttons, 
> L103: Needs Node.js. It asks which agents to install for.

## 星数曲线

```mermaid
xychart-beta
    title "ItzYourHacker/no-slop 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 11
    line [7, 9, 10, 10]
```

2026-12-30 7 → 2027-01-02 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `feb732ed3e1e` · [字段定义](../../DATASET.md)*
