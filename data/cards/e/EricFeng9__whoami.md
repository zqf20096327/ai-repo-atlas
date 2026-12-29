# EricFeng9/whoami

⭐ 13 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/EricFeng9/whoami) · 个人维护 · 中文 README

**跨 AI Agent 共用个人上下文的 Markdown 记忆框架**

一套由用户保管的个人上下文仓库规范：提供 Markdown 文件结构、AGENTS.md 读写规则、INDEX.md 索引与「元事件」机制，让多个 AI Agent 读写同一份个人记忆。Agent 在聊天中把值得记住的事写入仓库，换 Agent 后通过仓库地址与 System Prompt 接入即可延续上下文；支持手动修改笔记、待办流转、只读授权与版本升级流程。基础功能只需 Agent 能读写文件，扩展功能（日历、邮件等）取决于 Agent 可接入的外部工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 文件结构 + AGENTS.md 规则 + INDEX.md 索引的通用记忆格式
- 元事件机制：一件事一份原始记录，多入口链接与状态流转
- 推荐存放在用户自己的 GitHub 私有仓库，支持跨设备同步
- 提供 rules/upgrade.md 的框架升级流程，保留个人记录

## 适用场景

- 换用不同 AI Agent 时延续同一份个人记忆
- 让多个 Agent 共同维护待办清单和生活记录
- 手动编辑一行笔记即可更新所有 Agent 读到的内容

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L7: 本框架可以让你用最低的成本搭建并维护自己的个人上下文仓库，让不同的 Agent 共用一份个人上下文。搭建并接入本框架到任意一个Agent后，其会在聊天过程中把值得记住的事整理成笔记，把针对你的个人记忆写入到同一个上下文仓库中，让不同
> L97: **你用的 Agent 负责从聊天中整理出这些信息，Who-am-I 提供一套通用的文件结构和读写规则。** 一个 Agent 写下来的记录，另一个 Agent 也知道去哪里找、该怎么更新。

## 星数曲线

```mermaid
xychart-beta
    title "EricFeng9/whoami 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 3 --> 14
    line [4, 5, 13, 13]
```

2026-12-16 4 → 2026-12-29 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `48fd4a2afca5` · [字段定义](../../DATASET.md)*
