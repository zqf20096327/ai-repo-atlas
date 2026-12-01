# sugurutakahashi-1234/ai-chat-md-export

⭐ 63 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/sugurutakahashi-1234/ai-chat-md-export) · [官网](https://www.npmjs.com/package/ai-chat-md-export) · 个人维护

**将 ChatGPT/Claude 聊天记录转为 Markdown 的离线 CLI 工具**

本地运行的隐私优先 CLI 工具，读取 ChatGPT 与 Claude 导出的 conversations.json，转换为带时间戳、角色标记的 Markdown（或 JSON）文件。支持按日期范围过滤、关键词搜索、合并或拆分文件、文件名编码选择、dry-run 预览，跨 Windows/macOS/Linux 分发。提供 Homebrew、npm（需 Node.js 26+）与预编译二进制三种安装途径，转换过程完全离线、无数据外传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线本地处理 ChatGPT 与 Claude 的 conversations.json 导出
- 按日期范围过滤与关键词搜索
- 输出 Markdown/JSON，支持单文件合并与文件名编码选项
- Homebrew、npm、预编译二进制多渠道安装

## 适用场景

- 备份并永久保存自己的 AI 对话记录
- 把聊天记录导入笔记应用或用脚本/文本工具处理
- 在大体量历史中按日期或关键词筛选特定对话

## 场景标签

 · 领域:开发工具/数据转换

## 证据(README 行号)

> L14: Command-line tool for converting ChatGPT and Claude chat history to readable Markdown files
> L24: `ai-chat-md-export` is a **privacy-first** CLI tool that converts ChatGPT and Claude conversations into organized, 
> L42: - 💻 **Cross-Platform** - Available for Windows, macOS, and Linux

## 星数曲线

```mermaid
xychart-beta
    title "sugurutakahashi-1234/ai-chat-md-export 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-27", "2026-12-01"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-10-29 62 → 2026-12-01 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `da0642d187ee` · [字段定义](../../DATASET.md)*
