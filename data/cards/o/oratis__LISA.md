# oratis/LISA

⭐ 219 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/oratis/LISA) · [官网](https://meetlisa.ai) · 组织维护 · 中文 README

**个人 AI 助手：日程规划、写作与个人知识库，本地或云运行**

面向个人的开源 AI 助手，提供四种运行入口：签名 Mac 应用、CLI/自托管 Web、LISA Cloud 托管服务与 iOS 客户端。功能覆盖计划与写作草稿、跨会话的记忆与身份持久化（SOUL/DESIRES/HEARTBEAT 机制）、个人知识库（文章与视频转录摄取、链接 wiki 检索）、并行编码 agent 管理（Fleet 多任务 worktree 隔离）、22 个只读本地数据连接器。本地数据存于 ~/.lisa；Warden 审批机制默认开启，托管任务默认关闭。限制：Cloud 与 Mac 是独立实例，数据不自动同步；本地存储不等于本地推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种入口：Mac 应用（DMG）、CLI/自托管 Web、LISA Cloud、iOS
- SOUL/DESIRES/HEARTBEAT 持久化身份、记忆与定时自主任务
- Fleet 并行运行 Claude Code/Codex 任务，每任务独立 worktree 与 OS 沙箱
- 22 个只读连接器覆盖文档、任务、日历、邮件与设计工具

## 适用场景

- 让助手规划日程并起草消息、生成可编辑草稿
- 建立个人知识库：保存链接、摄取文章与视频转录、检索 wiki
- 在 Mac 上并行管理多个编码 agent 任务并审批每一步修改
- 通过 Discord/飞书等消息渠道接入自己的工作流

## 场景标签

`AI 助手` `编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L14: **An open-source AI Personal Assistant for planning, writing and personal knowledge.** Plan a day, draft a message,
> L61: - **Run coding agents in parallel, on this Mac or a paired one.** Control observes Claude Code, Codex, Cursor CLI, 

## 星数曲线

```mermaid
xychart-beta
    title "oratis/LISA 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-16", "2026-12-20", "2026-12-25", "2027-01-02"]
    y-axis "stars" 217 --> 246
    line [243, 244, 225, 220, 219, 219]
```

2026-12-04 243 → 2027-01-02 219（-24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5c1f493fbfa4` · [字段定义](../../DATASET.md)*
