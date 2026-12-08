# naveedharri/baalda

⭐ 411 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/naveedharri/baalda) · [官网](https://baalda.com) · 组织维护

**团队共享的第二大脑：Markdown 文件协同编辑，AI 可读写**

Baalda 是一款面向团队笔记与知识的桌面应用：笔记以普通 .md 文件存于本地磁盘，通过 CRDT 实现多人实时协同编辑，并支持文件夹级共享权限（view/edit）。AI 接入方式有二：本地 agent（如 Claude Code、Codex）直接编辑 vault 文件夹，云端 agent 通过 MCP 连接并继承连接者的权限。搜索、链接、标签本地运行，可离线使用；提供托管服务，服务器亦可自托管（Node + Postgres）。Apache-2.0 开源，ee/ 目录含商业特性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笔记为本地普通 .md 文件，可用任意编辑器打开或纳入 Git
- CRDT 实时协同：人、AI、队友的编辑合并而非互相覆盖
- 本地 agent 直接编辑文件，云端 agent 经 MCP 连接且权限随人
- 可自托管（Node + Postgres，docker compose 部署）

## 适用场景

- 团队知识库实时协同编辑并保持本地 Markdown 所有权
- 让 AI 助手以团队成员身份读写共享笔记
- 离线环境下本地使用笔记，联网后同步

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L13: Baalda is a desktop app for your team's notes and knowledge. Every note is a plain `.md` file in a folder on your c
> L17: - **Your AI as a teammate.** A local agent (Claude Code, Codex) edits the files directly. Cloud agents connect over
> L24: The `.md` file on disk is the source of truth. A live CRDT keeps every open copy in sync, so edits from a person, a

## 星数曲线

```mermaid
xychart-beta
    title "naveedharri/baalda 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 288 --> 421
    line [299, 326, 327, 332, 338, 343, 351, 357, 361, 366, 373, 376, 380, 382, 388, 390, 392, 398, 403, 404, 406, 408, 410, 410]
```

2026-11-08 299 → 2026-12-08 410（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ef07ad9a74e0` · [字段定义](../../DATASET.md)*
