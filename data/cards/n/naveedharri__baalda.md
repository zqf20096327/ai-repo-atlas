# naveedharri/baalda

⭐ 450 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/naveedharri/baalda) · [官网](https://baalda.com) · 组织维护

**给团队的 Markdown 知识库：实时协作并由 AI 读写**

桌面应用形态的团队笔记与知识库，笔记以普通 .md 文件存储在本地文件夹，通过 CRDT 实现多人实时协同编辑，支持文件夹共享、按人或按组的查看/编辑权限、离线搜索与链接标签，恢复联网后同步。AI 接入分两条路径：本地 agent（Claude Code、Codex 等 CLI）直接编辑 vault 文件；云端 agent 通过 MCP 以 token 连接并继承连接者的权限。提供 macOS/Windows/Linux 安装包，服务端可自托管（Node + Postgres）。ee/ 目录含商业许可功能。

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

- 笔记为磁盘上的普通 Markdown 文件，可用任意编辑器打开或放入 Git
- CRDT 实时协同，人、AI 与队友的编辑合并而非覆盖
- 本地 agent 直接编辑文件，云端 agent 经 MCP 连接且权限继承自连接者
- 支持 Docker Compose 自托管，同一套服务端代码

## 适用场景

- 团队共用一套可离线使用的 Markdown 知识库并实时协同编辑
- 让 AI 助手以队友身份读写团队笔记并遵守共享权限
- 自托管场景下掌控知识库数据与部署

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L17: - **Your AI as a teammate.** A local agent (Claude Code, Codex) edits the files directly. Cloud agents connect over
> L24: The `.md` file on disk is the source of truth. A live CRDT keeps every open copy in sync, so edits from a person, a
> L44: **Cloud agents** use MCP. Create a token in **Vault settings → MCP**, then add the server, for example in Claude Co

## 星数曲线

```mermaid
xychart-beta
    title "naveedharri/baalda 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 400 --> 454
    line [404, 406, 408, 410, 411, 412, 417, 418, 419, 423, 434, 437, 438, 441, 442, 447, 449, 450, 450]
```

2026-12-04 404 → 2027-01-02 450（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d06841010043` · [字段定义](../../DATASET.md)*
