# naveedharri/baalda

⭐ 441 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/naveedharri/baalda) · [官网](https://baalda.com) · 组织维护

**基于本地 Markdown 的团队协作知识库，AI 可读写共享笔记**

桌面应用形式的团队笔记与知识管理工具：所有笔记为磁盘上的普通 Markdown 文件，通过 CRDT 实现多人实时协作编辑，支持文件夹/单笔记级别的查看/编辑权限控制与离线本地搜索。AI 接入方式有两种：本地 agent（Claude Code、Codex 等 CLI）直接编辑 vault 文件夹；云端 agent（Claude、ChatGPT）经 MCP 服务端连接，AI 继承创建 token 者的权限。Apache-2.0 开源，可托管或自建（Node+Postgres，提供 docker compose 部署），ee/ 目录含商业授权功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笔记为本地普通 Markdown 文件，可用任意编辑器打开或放入 Git
- CRDT 实时协作，人、AI 与队友的编辑合并而非覆盖
- 本地 agent 直接编辑文件，云端 agent 经 MCP 连接并继承用户权限
- 按人/组的文件夹与单笔记粒度权限，支持离线使用

## 适用场景

- 团队用共享 Markdown 笔记做协作知识库
- 让 Claude Code 等 CLI agent 直接读写团队笔记
- 自托管部署并按组管理笔记访问权限

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L13: Baalda is a desktop app for your team's notes and knowledge. Every note is a plain `.md` file in a folder on your c
> L17: - **Your AI as a teammate.** A local agent (Claude Code, Codex) edits the files directly. Cloud agents connect over
> L42: **Local agents** need no setup. Point Claude Code, Codex or any CLI tool at your vault folder and it edits the note

## 星数曲线

```mermaid
xychart-beta
    title "naveedharri/baalda 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 377 --> 446
    line [382, 388, 390, 392, 398, 403, 404, 406, 408, 410, 411, 412, 417, 418, 419, 423, 434, 437, 438, 441, 441]
```

2026-11-24 382 → 2026-12-23 441（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ded247feef60` · [字段定义](../../DATASET.md)*
