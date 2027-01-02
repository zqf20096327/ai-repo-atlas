# hubzoid/hubzoid

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hubzoid/hubzoid) · [官网](https://hubzoid.com) · 组织维护

**团队内部 AI agent 平台：知识规则文件化，一次定义多端复用**

Hubzoid 把一个文件夹中的知识、规则与工具（Markdown 文件）构建成可共享的内部 agent，提供三种使用方式：Web/Slack 聊天问答（回答标注来源文件）、按需或定时的 workflows、以及通过 MCP 接入 Claude Code 等已有助手。运行依赖本机已登录的 Claude Code 或 Codex，也可使用模型 API key。带团队功能：登录、按人与按 agent 的访问控制、操作审批、运行记录、评测与预算管理。Apache-2.0 开源，支持本地与自托管服务器部署。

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

- 知识/规则/工具以 Markdown 文件形式存在，可用 Git 版本管理
- 一份 hub 三种用法：chat、workflows、MCP 接入已有助手
- 团队控制：登录、权限、审批、运行记录、评测与预算
- 回答标注来源文件，可核验

## 适用场景

- 把团队内部规则和知识做成可问答的 agent
- 通过 MCP 让 Claude Code/Codex 复用同一份团队知识
- 定时重复运行报告或检查类任务
- 自托管部署并按人管理访问权限与预算

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Hubzoid turns a folder of your knowledge, rules and tools into an agent you can use yourself and share with your 
> L24: - **One hub, three ways to use it.** Ask in **chat**, run repeatable **workflows** on demand or on a schedule, or b
> L26: - **Built for a team.** Sign-in, access per person and per agent, approvals before consequential actions, and a rec

## 星数曲线

```mermaid
xychart-beta
    title "hubzoid/hubzoid 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-02"]
    y-axis "stars" 19 --> 23
    line [20, 22, 22]
```

2026-12-04 20 → 2027-01-02 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `05df8fe51bca` · [字段定义](../../DATASET.md)*
