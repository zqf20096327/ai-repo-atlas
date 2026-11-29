# nico2sh/kimun

⭐ 67 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/nico2sh/kimun) · [官网](https://nico2sh.github.io/kimun/) · 个人维护

**本地 Markdown 笔记应用：桌面+终端双端，带语义搜索与 MCP 接入**

以 Rust 编写的本地优先笔记应用，提供桌面版与 Ratatui 终端版，共用同一文件夹中的纯 Markdown 笔记，可与其他笔记工具共用数据。功能包括快速搜索、wikilinks 与反链、属性字段、日志、多工作区、Vim 模式与 67 个内置主题。可选接入：通过 MCP 服务器让 AI 助手读写笔记（修改前自动备份），或安装本地服务器提供按语义的搜索与 Ask 问答，首次启动下载几百 MB 模型。开发阶段活跃，更新可能破坏配置文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 桌面与终端双端共用本地 Markdown 笔记文件夹
- 通过 MCP 服务器或 skill 让 AI 助手搜索、读取、编辑笔记
- 可选本地服务器提供语义搜索与 Ask 问答
- wikilinks、反链、属性、工作区、67 个内置主题

## 适用场景

- 在终端里快速记笔记和搜索本地知识库
- 让 Claude Code 等 AI 助手帮我整理和检索笔记
- 本地保存笔记，无需账号与联网

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: **Kimün** is a note-taking app with a desktop app and a terminal app. Both use the same notes. Your notes are plain
> L64: - AI (optional): let an AI assistant read and write your notes through an MCP server or a skill. The optional Kimün
> L90: claude mcp add kimun -- kimun mcp

## 星数曲线

```mermaid
xychart-beta
    title "nico2sh/kimun 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-21", "2026-11-28", "2026-11-29"]
    y-axis "stars" 62 --> 68
    line [63, 64, 63, 64, 65, 66, 67, 67]
```

2026-10-27 63 → 2026-11-29 67（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `188d80e01c50` · [字段定义](../../DATASET.md)*
