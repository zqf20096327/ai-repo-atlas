# Pilotager/T-Note

⭐ 4 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/Pilotager/T-Note) · 个人维护 · 中文 README

**macOS 本地优先 Markdown 笔记应用，内置供 AI Agent 读取的 MCP 服务**

面向开发者、技术作者与研究者的 macOS 桌面 Markdown 笔记本：笔记、附件、修订历史与全文索引存于本地 SQLite（FTS5 Trigram 检索），提供 CodeMirror 6 + Vim 编辑、分屏实时预览、双向链接、三方合并与可选 CouchDB 端到端加密同步。AI 部分为内置仅监听 127.0.0.1 的 MCP & HTTP 本地服务，默认只读、Bearer Token 鉴权，可一键复制 Claude Code/Cursor/Claude Desktop/Codex 接入配置。需 Node.js 24.15+，从源码运行或 npm 打包为 dmg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置仅监听本机回环地址的 MCP & HTTP 服务，默认只读、可轮换 Bearer Token
- SQLite FTS5 Trigram 中英文毫秒级全文检索与双向反链索引
- Vim 模式（Normal/Visual/Ex、宏录制）与 Telescope 式模糊命令面板
- 三方无损合并与可选 CouchDB AES-256-GCM 端到端加密同步

## 适用场景

- 在本地管理 Markdown 笔记、任务与双链知识库
- 把笔记内容以引用链接方式粘贴给 AI 编程助手处理
- 接入自建 CouchDB 在多设备间加密同步笔记

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L24: **T-Note** 是一款面向开发者、技术作者与研究者的桌面级本地 Markdown 笔记应用。所有笔记、附件、修订历史与全文索引均保存在本地 SQLite 数据库中，无云端锁定；同时融合了 macOS 原生毛玻璃视觉、深度定制
> L66: T-Note 内置仅监听本机回环地址（`127.0.0.1`）的 **MCP & HTTP 本地服务**，采用可轮换的 Bearer Token 鉴权，**默认只读**；你可在 **偏好设置 → 本地服务** 按需开启写入权限，一

## 星数曲线

```mermaid
xychart-beta
    title "Pilotager/T-Note 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `946e303b6ed7` · [字段定义](../../DATASET.md)*
