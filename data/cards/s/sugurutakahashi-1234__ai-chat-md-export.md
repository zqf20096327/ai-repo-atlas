# sugurutakahashi-1234/ai-chat-md-export

⭐ 63 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/sugurutakahashi-1234/ai-chat-md-export) · [官网](https://www.npmjs.com/package/ai-chat-md-export) · 个人维护

**将 ChatGPT/Claude 聊天记录导出为可读 Markdown 的离线 CLI 工具**

本地运行的命令行工具，读取 ChatGPT 或 Claude 官方导出的 conversations.json，转换为带时间戳、角色标记和格式保留的 Markdown（或 JSON）文件，按日期与清洗后的标题命名。支持日期范围过滤、关键词搜索、单文件合并、dry-run 预览。全程离线处理，无数据传输；npm 分发要求 Node.js 26+，另提供 Homebrew 与预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 ChatGPT/Claude 官方导出的 conversations.json 并转为格式化 Markdown
- 日期范围过滤与大小写不敏感的关键词搜索
- 全本地处理，无数据外传
- 支持 dry-run 预览与多会话合并输出

## 适用场景

- 把 AI 聊天记录永久存档为本地纯文本文件
- 用 grep/文本工具搜索和分析自己的对话历史
- 导入笔记应用或纳入版本控制管理对话记录

## 场景标签

 · 领域:个人数据管理/工具

## 证据(README 行号)

> L14: Command-line tool for converting ChatGPT and Claude chat history to readable Markdown files
> L24: `ai-chat-md-export` is a **privacy-first** CLI tool that converts ChatGPT and Claude conversations into organized, 

## 星数曲线

```mermaid
xychart-beta
    title "sugurutakahashi-1234/ai-chat-md-export 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-27", "2026-12-07"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-11-07 62 → 2026-12-07 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d9ec360f7b74` · [字段定义](../../DATASET.md)*
