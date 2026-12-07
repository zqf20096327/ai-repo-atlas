# nico2sh/kimun

⭐ 70 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/nico2sh/kimun) · [官网](https://nico2sh.github.io/kimun/) · 个人维护

**本地 Markdown 笔记应用，桌面+终端双端，可接 AI 助手**

基于 Rust/Ratatui 的笔记应用，提供桌面与终端两个版本，共享同一份本地 Markdown 笔记文件夹，无账号无追踪。核心功能包括按词/名/标签/链接/属性搜索、wikilinks 与反向链接、属性、日志、多工作区、Vim 模式、67 个主题和脚本化命令行。AI 部分可选：通过 MCP server 或 skills 让助手读写笔记，Ask 功能从笔记回答问题（需自选 AI provider），并内置 Karpathy 式 AI 维护 wiki 的框架（OKF 开放格式、sources 保护）。README 提示项目处于快速开发中，更新可能破坏配置。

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

- 桌面与终端双端共享本地 Markdown 笔记，兼容 Obsidian/Logseq 文件夹
- MCP server 一条命令接入 Claude Code，另有 skills 安装方式
- 内置 Karpathy wiki 方法框架：OKF 格式、sources 只读保护、过期页面检查
- 语义搜索为可选构建特性（embeddings），发布版默认关闭

## 适用场景

- 本地优先地管理 Markdown 笔记与知识库
- 让 AI 助手通过 MCP 搜索、读取、编辑笔记
- 用 AI 助手收集网页资料并自动维护 wiki 页面

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L14: **Kimün** is a note-taking app with a desktop app and a terminal app. Both use the same notes. Your notes are plain
> L65: - AI (optional): an AI assistant can read and write your notes. It uses an MCP server or a skill. Ask answers quest
> L117: Your assistant writes and judges. Kimün saves, protects, and checks. Kimün makes no call to an AI model for the wi

## 星数曲线

```mermaid
xychart-beta
    title "nico2sh/kimun 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-11-21", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 62 --> 71
    line [63, 64, 65, 66, 67, 68, 69, 70, 70]
```

2026-11-07 63 → 2026-12-07 70（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3d3af76ad6de` · [字段定义](../../DATASET.md)*
