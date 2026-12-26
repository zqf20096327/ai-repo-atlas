# atrislabs/atris

⭐ 72 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/atrislabs/atris) · [官网](https://atris.ai) · 组织维护

**为编码 agent 团队提供跨会话共享记忆、任务与工作区的 CLI**

atris 是一个 npm 全局安装的 CLI，在仓库中生成 atris/ 文件夹（MAP.md 导航、任务清单、每日日志、wiki），供 Claude Code、Codex、Cursor 等编码 agent 在每次会话前读取，实现跨会话、跨 agent 的项目记忆共享。提供任务认领/验收流程（task accept）、autopilot 连续执行、member run 多 helper 协作、aeo scan 检查答案引擎可读性、静态站点发布与 Element 业务流程。部分功能（ax 聊天、云运行、集成）需 atris 登录，风险性工作等待人工确认。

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

- 以仓库内纯文件（MAP.md/wiki/logs/task）作为编码 agent 的持久共享记忆
- 任务带验证命令与验收流程，git 中可审查
- autopilot 与 member run 支持多 agent/多 helper 分工
- aeo scan 评估 ChatGPT/Claude/Perplexity 对站点的可读性并生成 llms.txt 草稿

## 适用场景

- 让多个编码 agent 会话之间接续同一份项目记忆与任务清单
- 用带验证命令的任务驱动 agent 完成并证明工作
- 检查自家网站在答案引擎中的可读性

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **atris**: you say what you want in plain words. atris builds it, checks it and shows you proof.
> L5: It adds an `atris/` folder to your repo that every coding agent reads before it works: a map of the code, a task lis
> L117: Atris gives Claude Code, Codex, Cursor and any other agent a memory that lasts across sessions. The memory is plai

## 星数曲线

```mermaid
xychart-beta
    title "atrislabs/atris 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-11-27 71 → 2026-12-26 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `76b6bd49d276` · [字段定义](../../DATASET.md)*
