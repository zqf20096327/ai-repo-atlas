# GUYI-AI/gugu

⭐ 415 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/GUYI-AI/gugu) · [官网](https://gugu.nextmind.space) · 组织维护 · 中文 README

**连接 agent 与团队成员的桌面/安卓协作客户端**

gugu 是一个桌面与 Android 客户端，用户在自己的机器上运行 Claude Code、Codex 等 agent，并在共享群组与文件中与他人协作。功能包括聊天/文件/App 并排的工作区分屏、群组共享文件夹与文件实时交付、个人助理提醒与日程、按任务选择引擎与模型（内置模型/API key/自有 Claude Code 与 Codex 登录）、主 agent 派生子 agent 的项目树、MCP 服务器与应用市场（开源 App 经审核上架）、SSH 或远程隧道添加机器。后端依赖 gugu-supabase 提供账号、消息、同步与权限。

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

- 在共享群组中运行 Claude Code/Codex 等 agent 并与多人协作
- 主 agent 派生按职能命名的子 agent，项目树展示分工
- 应用市场中的开源 App 为 agent 提供工具与 Skills，支持 MCP 服务器接入
- 按任务选择引擎与模型：内置模型、API key 或自有 Claude Code/Codex 登录

## 适用场景

- 让 agent 与团队成员在同一群组中交接工作、共享上下文
- 通过群组文件夹让 agent 直接编辑我正在打开的文档
- 用主 agent 拆解大任务并追踪各子 agent 的产出
- 通过 SSH/远程隧道把 agent 接到自己的服务器上运行

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: gugu is a desktop and Android client. You run Claude Code, Codex and other agents on your own machines, and work wi
> L46:  07 · MCP and Skills <a href="https://github.com/GUYI-AI/gugu/releases/download/assets-2/gugu-readme-card-tools-en-
> L49:  </a> Add MCP servers in the library. Installed Apps bring their own tools and Skills for agents.

## 星数曲线

```mermaid
xychart-beta
    title "GUYI-AI/gugu 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 293 --> 427
    line [304, 310, 313, 332, 337, 339, 340, 344, 345, 346, 347, 349, 351, 354, 358, 365, 366, 367, 366, 367, 373, 378, 415, 416, 415, 415]
```

2026-11-08 304 → 2026-12-08 415（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b276ec1c489f` · [字段定义](../../DATASET.md)*
