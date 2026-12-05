# GUYI-AI/gugu

⭐ 415 · TypeScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/GUYI-AI/gugu) · [官网](https://gugu.nextmind.space) · 组织维护 · 中文 README

**连接 AI agent 与人类成员的桌面/Android 协作客户端**

gugu 提供桌面与 Android 客户端，用户在自己机器上运行 Claude Code、Codex 等 agent，与agent 及其他成员在共享群组中协作：聊天、文件与 App 并排展示，群组共享文件夹并实时同步 agent 的文件修改。支持按任务选择引擎与模型（内置模型、API key 或自有 Claude Code/Codex 登录）、agent 拆分子任务的项目树、MCP 服务器接入、市场安装的开源 App（Calendar、Data Lens、Gugu Office 等），以及通过 SSH 或远程隧道把 agent 加到其他机器。后端账号、同步等由配套 gugu-supabase 仓库承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群组内人与 agent 共享聊天、文件与任务，agent 修改实时落入打开的文件
- 每任务可选引擎与模型：内置模型、API key 或自有 Claude Code/Codex 登录
- 主 agent 拆分任务给命名子 agent，项目树展示分工
- MCP 服务器库、App 市场（开源并经审核）、SSH/隧道接入远程机器

## 适用场景

- 人和多个 AI agent 在同一群里推进发布清单等协作任务
- 让 agent 在群聊里编辑文档/表格并即时看到修改
- 给自己的 agent 接入 MCP 工具和 App 市场
- 通过隧道把家里的服务器接入 agent 运行池

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L15: gugu is a desktop and Android client. You run Claude Code, Codex and other agents on your own machines, and work wi
> L35:  </a> Pick an engine and a model for each task: gugu's models, an API key, or your own Claude Code and Codex sign-i

## 星数曲线

```mermaid
xychart-beta
    title "GUYI-AI/gugu 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 293 --> 426
    line [304, 310, 313, 332, 337, 339, 340, 344, 345, 346, 347, 349, 351, 354, 358, 365, 366, 367, 366, 367, 373, 378, 415]
```

2026-11-08 304 → 2026-12-05 415（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d9a939d7b929` · [字段定义](../../DATASET.md)*
