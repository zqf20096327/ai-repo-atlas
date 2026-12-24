# hubzoid/hubzoid

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/hubzoid/hubzoid) · [官网](https://hubzoid.com) · 组织维护

**团队内部 AI agent 平台：知识规则文件化，复用于聊天/工作流/MCP**

将团队的知识、规则与工具整理为 Markdown 文件夹（hub），构建成可共享的内部 agent。使用方式三种：Web 应用聊天（含来源引用）、按需或定时运行工作流、通过 MCP 接入 Claude Code 等既有助手。运行依赖本机已登录的 Claude Code 或 Codex，也可使用模型 API key。提供团队功能：登录与权限、行动前审批、运行记录、评测与预算控制。以 Python 包发布，支持 Docker/Compose、systemd VM、AWS CloudFormation 等部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 知识、技能与 agent 指令以 Markdown 文件组织，可 Git 版本管理
- 一个 hub 三种使用方式：聊天、工作流、MCP 接入自有助手
- 团队控制：登录、逐人授权、审批、运行记录、评测与预算
- 回答附来源文件引用，并可用 eval 检查答案一致性

## 适用场景

- 把团队规则和内部知识做成可问答的共享 agent
- 定时或按需运行重复性报告与检查类工作流
- 通过 MCP 让 Claude Code 等助手复用同一套团队知识
- 在自己控制的服务器上部署带权限管理的内部 agent

## 场景标签

`Agent 框架` `工作流自动化` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Hubzoid turns a folder of your knowledge, rules and tools into an agent you can use yourself and share with your 
> L24: - **One hub, three ways to use it.** Ask in **chat**, run repeatable **workflows** on demand or on a schedule, or b
> L25: - **Runs on the login you already have.** Claude Code or Codex signed in on your machine is enough. A model API key

## 星数曲线

```mermaid
xychart-beta
    title "hubzoid/hubzoid 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-24"]
    y-axis "stars" 18 --> 23
    line [19, 20, 22, 22]
```

2026-11-25 19 → 2026-12-24 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `55f5b0fd74f0` · [字段定义](../../DATASET.md)*
