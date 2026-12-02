# shannonbay/Quarterdeck

⭐ 47 · TypeScript · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/shannonbay/Quarterdeck) · 个人维护

**把 Claude Code 变成按计划后台运行的个人助理插件**

Quarterdeck 是一个 Claude Code 插件（MCP server 形式）：用户用 /goal-new 下达目标后，代理在 Claude Code 会话后台按日程或 watch 触发运行；每次执行动作前在 Goals 面板或手机端等待用户批准，拒绝反馈会被记入记忆影响后续运行；watch 是模型外的廉价检查（gh 命令、feed、文件夹、网页、邮件搜索），见到新内容才启动运行；每次运行显示 token 与耗时。安装需 Claude Code 与 Node.js 22.13+，通过 claude plugin marketplace 两条命令完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条 /goal-new 提示即可建立持续后台运行的目标
- 动作前经 Goals 面板或手机推送等待人工批准（human-in-the-loop）
- watch 机制：模型外的检查器发现新事件才唤醒运行
- 每类动作分 off/propose/auto 三档，连续批准 10 次可转自动

## 适用场景

- 让代理持续维护自己的 GitHub 仓库（修 issue、审 PR、盯 CI）
- 自动在 Marketplace 挂商品并与买家议价（每条消息需批准）
- 每周扫描职位信息、整理收件箱、清理下载目录等例行事务

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7: shannonbay/Quarterdeck MCP server
> L26: It's a Claude Code plugin that turns Claude into a personal assistant: it keeps looking after the things you hand i
> L28: You give it **goals**: "sell my birdcage on facebook marketplace", "fix new issues on my repo", "find me the three 

## 星数曲线

```mermaid
xychart-beta
    title "shannonbay/Quarterdeck 星数(近 14 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02"]
    y-axis "stars" 12 --> 50
    line [15, 20, 21, 23, 24, 31, 37, 38, 41, 42, 44, 46, 47, 47]
```

2026-11-10 15 → 2026-12-02 47（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `9015ca9f4e7d` · [字段定义](../../DATASET.md)*
