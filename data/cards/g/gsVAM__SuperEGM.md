# gsVAM/SuperEGM

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/gsVAM/SuperEGM) · 个人维护

**把 Claude Code 变成 AI 工程团队的插件：从想法到待合并 PR**

一个 Claude Code 插件，在用户自己的 GitHub 仓库内组织多个 agent 协作：先与用户头脑风暴形成书面 spec，由未见过对话的隔离 reviewer 多轮评审并按 sha256 冻结，再为每个工作单元生成 GitHub issue，多个 builder 各自分支、测试先行、以 SuperEGM GitHub App 身份并行开发并开 PR，PR 经 foreman 复查与 CI 验证后交用户合并。工作流含 judge 裁决、stale 指令清理、追踪树与事后复盘。依赖 Claude Code、git、gh CLI 与 python3；合并始终只能由人执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- elephant（长记忆主会话）+ goldfish（隔离 fresh agent）的分工机制
- spec 评审冻结于 sha256，builder 须在 base 分支字节一致时才启动
- builder 以 GitHub App 身份提交、一小时 token、删除或削弱测试为 high finding
- 可选 GPT reviewer/judge 与 Claude 并列，避免单一厂商自证

## 适用场景

- 在个人或团队 GitHub 仓库中并行推进多个测试先行的工作单元
- 让隔离评审 agent 对 AI 生成的代码做二次检查后再合并
-  overnight 留守模式下让 judge 代答问题、次日醒来合并 PR

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11:  A Claude Code plugin
> L16: SuperEGM turns Claude Code into a small, disciplined software team that works in your GitHub repository. You descri

## 星数曲线

```mermaid
xychart-beta
    title "gsVAM/SuperEGM 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-21"]
    y-axis "stars" 2 --> 23
    line [3, 18, 19, 20, 21, 22, 22]
```

2026-12-02 3 → 2026-12-21 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9d8d633a08da` · [字段定义](../../DATASET.md)*
