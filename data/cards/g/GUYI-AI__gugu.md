# GUYI-AI/gugu

⭐ 415 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/GUYI-AI/gugu) · [官网](https://gugu.nextmind.space) · 组织维护 · 中文 README

**桌面与 Android 客户端：连接 agent 与人，共享上下文协作**

gugu 是一个桌面与 Android 客户端，用户在自己机器上运行 Claude Code、Codex 等 agent，并在群组中与 agent 和其他人共同工作。核心机制：每个群组带共享文件夹，agent 对文件的修改实时落入用户打开的文档；每任务可选引擎与模型（官方模型、API key 或自有 Claude Code/Codex 登录）；主 agent 可派生子 agent 并以项目树展示分工；支持在库中添加 MCP server，应用市场提供开源 App（人用页面、agent 用工具）；支持 SSH/远程隧道把 agent 接到服务器。提供两个仓库：客户端与基于 Supabase 的后端，可自托管。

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

- 群组内人机共享聊天、文件与 App，分屏并列视图
- 每任务可选模型来源：gugu 模型、API key 或自有 Claude Code/Codex 登录
- 主 agent 派生具名子 agent，项目树展示分工
- 库中添加 MCP server，市场 App 自带工具与 Skills

## 适用场景

- 和 agent、同事在同一个群组里过发布清单、共享文件
- 把大任务交给一个主 agent，让它拆解给子 agent 并跟踪谁做了什么
- 用 SSH 或远程隧道把 agent 跑在自己的服务器上
- 自托管一套多端同步的 agent 协作环境

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: gugu is a desktop and Android client. You run Claude Code, Codex and other agents on your own machines, and work wi
> L35:  </a> Pick an engine and a model for each task: gugu's models, an API key, or your own Claude Code and Codex sign-i
> L99: |GUYI-AI/gugu|Desktop clients, Android, headless server and shared agent runtime|

## 星数曲线

```mermaid
xychart-beta
    title "GUYI-AI/gugu 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 293 --> 427
    line [304, 310, 313, 332, 337, 339, 340, 344, 345, 346, 347, 349, 351, 354, 358, 365, 366, 367, 366, 367, 373, 378, 415, 416, 415]
```

2026-11-08 304 → 2026-12-07 415（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d3340579feae` · [字段定义](../../DATASET.md)*
