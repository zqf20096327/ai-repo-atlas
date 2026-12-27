# duzhenxun/pop-agent

⭐ 169 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/duzhenxun/pop-agent) · [官网](https://pop.xs25.cn/) · 个人维护 · 中文 README

**为本地编码 Agent 提供网页 UI：查看推理流、中途纠正、管理模型与工具**

一个本地优先的 Web 前端，为已安装的编码 Agent 引擎（pi、Codex、Claude Code、OpenCode、DSH 等 13 个引擎）提供可视化界面：展示思考块、工具调用、变更文件、token 与成本，支持回合中途插入纠正。会话沿用引擎自身的 JSONL/threads 文件，无数据库、无账号。以 npm 包与 macOS 安装包分发，监听 127.0.0.1:9090，内置免费公共中继实现远程访问，能力以引擎实际支持为准（能力矩阵）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生接入 13 个引擎，跨引擎 @委派、并行只读审计与多引擎 PK
- 常驻 Bots 与多 Bot 群聊（4 种派发模式、5 条防循环护栏）
- 会话即引擎自有文件，无数据库、无账号
- 12 种布局的无限画布与 Commander 模式指挥室

## 适用场景

- 在浏览器里观察编码 Agent 的推理与工具调用过程
- 回合进行中插入纠正而不打断任务
- 多引擎交叉验证同一问题的回答
- 手机上远程查看与控制本机 Agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **What it is**: a front end that lays an agent's *process* open — thinking blocks, tool calls, changed files, token
> L21: **What it isn't**: not another agent engine, and not a SaaS that moves your sessions to the cloud. It doesn't rewri
> L25: |01|**No database**|Sessions are the engine's own JSONL / threads. The web UI reads them, renames them, deletes the

## 星数曲线

```mermaid
xychart-beta
    title "duzhenxun/pop-agent 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-26", "2026-12-27"]
    y-axis "stars" 150 --> 170
    line [151, 158, 163, 164, 165, 166, 167, 168, 169, 169]
```

2026-11-28 151 → 2026-12-27 169（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8d88ca74ffdf` · [字段定义](../../DATASET.md)*
