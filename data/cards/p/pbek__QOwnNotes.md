# pbek/QOwnNotes

⭐ 5,991 · C++ · GPL-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/pbek/QOwnNotes) · [官网](https://www.qownnotes.org/) · 个人维护

**面向个人用户的本地 Markdown 笔记与待办管理软件**

用 C++/Qt 编写的开源纯文本记事本与待办管理器，跨 GNU/Linux、macOS、Windows 运行。笔记以 Markdown 纯文本文件存储，通过 Nextcloud/ownCloud 文件同步在移动设备上编辑检索，也支持 Syncthing、Dropbox。功能包括多笔记文件夹、wiki 式链接、脚本扩展与在线脚本仓库、AES-256 加密、Vim 模式、便携模式、60 多种语言；支持 CalDAV 待办与浏览器扩展摘录。内置 AI 支持：脚本可接入 OpenAI、Groq 等提供商，并内置 MCP 服务器供外部 AI agent 检索笔记。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笔记以纯文本 Markdown 文件存储，无需导入即可使用现有文件
- 与 Nextcloud/ownCloud Notes 同步，支持版本恢复与回收站恢复
- 内置 AI 支持（OpenAI、Groq 等脚本集成）与 MCP 服务器供外部 agent 读取笔记
- C++/Qt 实现，支持脚本扩展、AES-256 加密、Vim 模式与便携模式

## 适用场景

- 在桌面端管理纯文本 Markdown 笔记并同步到移动设备
- 配合 Nextcloud/ownCloud 管理待办清单与笔记版本
- 通过脚本接入 AI 提供商或让外部 AI agent 检索本地笔记

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L27: QOwnNotes is the **open source notepad** with
> L101: - built-in **AI support** with script integration for providers like **OpenAI** and **Groq**
> L102:  - includes a built-in **MCP server** so external AI agents can search and fetch notes securely

## 星数曲线

```mermaid
xychart-beta
    title "pbek/QOwnNotes 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 5916 --> 6000
    line [5923, 5949, 5955, 5956, 5957, 5959, 5960, 5962, 5966, 5970, 5971, 5972, 5973, 5972, 5974, 5977, 5982, 5983, 5984, 5987, 5993, 5991, 5991]
```

2026-11-06 5,923 → 2026-12-06 5,991（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8700d1afd6b0` · [字段定义](../../DATASET.md)*
