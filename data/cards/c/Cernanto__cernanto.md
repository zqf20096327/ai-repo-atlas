# Cernanto/cernanto

⭐ 48 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Cernanto/cernanto) · [官网](https://cernanto.com) · 个人维护

**用英文编写 AI agent 程序、编译为 TypeScript 并持久运行的语言**

Cernanto 是一种面向 AI agent 与工作流的编程语言：用户以纯英文编写 .cern.md 源文件，编译器借助编码助手生成并测试 TypeScript 实现，产物与英文源一同纳入 Git 版本管理。提供两类 agent：compiled agent 由代码决定动作并强制校验（如部件号比对、退款窗口检查），loop agent 由模型选择下一步工具。运行时记录调用日志，进程中断后可恢复调用；每个部署的 agent 自动暴露 MCP server 与 HTTP API。需 Node.js 26+，通过 npm 全局安装，本地运行时拒绝以 root 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 英文源文件编译为带测试的 TypeScript，变更只改英文
- 运行时日志记录，中断的调用可恢复并复用已记录结果
- 编译型 agent 可在模型提议动作前强制代码校验
- 每个部署的 agent 自动暴露 MCP server 与 HTTP API

## 适用场景

- 把工单分诊、发票审批等业务流程写成英文程序交给团队评审
- 用 MCP/HTTP 把 agent 暴露给 Claude Code 或自有应用调用
- 需要进程崩溃后恢复长时任务（含定时等待）的自动化
- 通过代码校验约束模型行为，防止误读产品编码或超期付款

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Cernanto is a programming language for AI agents and workflows.** Write a `.cern.md` file in plain English. For c
> L29: In a **compiled agent**, code decides when to act. In a **loop agent**, a model can choose the next tool as new evi
> L147: 1. **Edit the English.** The compiler reads the program and its dependencies. For a change, it can update the Type

## 星数曲线

```mermaid
xychart-beta
    title "Cernanto/cernanto 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-25 48 → 2026-12-26 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d34c5c32955e` · [字段定义](../../DATASET.md)*
