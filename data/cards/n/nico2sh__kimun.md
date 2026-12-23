# nico2sh/kimun

⭐ 74 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nico2sh/kimun) · [官网](https://nico2sh.github.io/kimun/) · 个人维护

**本地 Markdown 笔记应用：桌面+终端双端，带可选 AI 问答**

Kimün 是一款本地优先的笔记应用，提供桌面端与终端端（Ratatui 构建），共享同一份纯 Markdown 文件夹，无账号无追踪。功能包括按词/标签/链接/属性搜索、wikilinks 与反链、属性、日志、多工作区、Vim 模式、67 个内置主题与命令行脚本用法。AI 为可选功能：通过 MCP 服务器或技能让助手读写笔记、以所选 provider 回答问题，并内置 Karpathy 式 AI 维护 wiki 方法，采用 Open Knowledge Format。项目处于活跃开发中，更新可能破坏配置文件。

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

- 桌面端与终端端共享同一份本地 Markdown 笔记文件夹
- MCP 服务器/技能接入 AI 助手，编辑前自动备份旧文本
- 内置 Karpathy 式 AI 维护 wiki 流程与 Open Knowledge Format
- 搜索为本地执行，wiki/MCP 工具本身不调用 AI 模型

## 适用场景

- 在本地管理 Markdown 笔记并与 Obsidian 等工具共用文件夹
- 让 AI 助手通过 MCP 搜索、读取并整理笔记
- 用 AI 助手从网页等原始来源维护可问答的 wiki

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L14: **Kimün** is a note-taking app with a desktop app and a terminal app. Both use the same notes. Your notes are plain
> L65: - AI (optional): an AI assistant can read and write your notes. It uses an MCP server or a skill. Ask answers quest
> L123: Ask answers a question from your notes. It runs in the app. Set an AI provider in Preferences, or run `kimun llm s

## 星数曲线

```mermaid
xychart-beta
    title "nico2sh/kimun 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 65 --> 75
    line [66, 67, 68, 69, 70, 71, 72, 71, 73, 74, 74]
```

2026-11-24 66 → 2026-12-23 74（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `8612b32d7749` · [字段定义](../../DATASET.md)*
