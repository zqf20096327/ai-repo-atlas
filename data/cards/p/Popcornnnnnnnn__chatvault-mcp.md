# Popcornnnnnnnn/chatvault-mcp

⭐ 578 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Popcornnnnnnnn/chatvault-mcp) · 个人维护 · 中文 README

**本地索引微信桌面 4.x 聊天记录，经 MCP 供 AI 客户端检索**

非官方的本地聊天记录检索工具：用本机已有密钥或自备密钥读取桌面聊天客户端 4.x 的 SQLCipher 4 数据库，同步为本地可读副本并建索引，通过 MCP（50/40 个工具）、REST API 和命令行提供搜索、语义搜索、未读整理、时间线、媒体读取与导出。默认只读、无遥测，发送消息与自动回复等功能需显式开启。主要支持 macOS，Windows/Linux 处于测试阶段，仅验证活体取钥与核心库同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP/REST/CLI 三种方式提供本地聊天记录检索
- 语义搜索向量可由本机 Ollama 或兼容服务生成
- 图片 OCR、语音转写（本机 Whisper）、文件正文提取
- 隐藏名单、脱敏、只读模式与防提示词注入

## 适用场景

- 让 Claude、Codex 或 Cursor 从聊天记录里找原话、总结群聊
- 汇总未回消息和群里 @我 的待办事项
- 导出聊天记录为 Obsidian、HTML、CSV 或 JSONL
- 用演示数据先试用再接入真实记录

## 场景标签

`语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11: **让 Claude、Codex 或 Cursor 从你的聊天记录里找原话、整理群聊、列出待办。** ChatVault 在你的电脑上为桌面聊天客户端 4.x 的记录建立索引。搜索在本机完成，没有遥测。你接入的 AI 能看到查询结
> L134: |**MCP**|默认 50 个工具，`--core-only` 为 40 个。可按需选择工具集，另有 5 个固定资源、3 个资源模板和 4 个提示词。支持 stdio、HTTP 和 SSE|
> L255: ChatVault 先使用本机密钥读取客户端的本地 SQLCipher 4 数据库，同步成本机的可读副本，再在副本上搜索和建立索引，最后通过 MCP、REST 或命令行提供给你。读取使用内置的纯 Python SQLCipher

## 星数曲线

```mermaid
xychart-beta
    title "Popcornnnnnnnn/chatvault-mcp 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 39 --> 627
    line [88, 102, 175, 535, 559, 578]
```

2026-12-26 88 → 2027-01-01 578（+490）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9e8a14508c26` · [字段定义](../../DATASET.md)*
