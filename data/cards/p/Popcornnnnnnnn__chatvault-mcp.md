# Popcornnnnnnnn/chatvault-mcp

⭐ 535 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Popcornnnnnnnn/chatvault-mcp) · 个人维护 · 中文 README

**把桌面聊天 4.x 本地记录索引成 MCP 工具，供 AI 检索**

在 macOS/Windows 本地为桌面聊天客户端 4.x 的加密数据库建立解密副本与索引，通过 MCP（默认 50 个工具）、REST API 和 CLI 提供搜索、语义搜索、时间线、防撤回、导出等功能。默认只读、本地解密与搜索、无遥测；发送/自动回复/通话助手等写操作需单独开启。SQLCipher 4 解密由内置纯 Python 实现。主要支持 macOS，Windows/Linux 处于测试阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLCipher 4 纯 Python 本地解密与索引，无遥测
- MCP 提供 50/40 个工具，支持 stdio/HTTP/SSE，另有 REST API
- 语义搜索向量由本机 Ollama 或兼容服务生成
- 多账号全链路隔离与防提示词注入机制

## 适用场景

- 让 Claude/Cursor 从聊天记录里找原话、总结群聊
- 跨会话搜索并整理未读与待办事项
- 导出聊天记录到 Obsidian/HTML/CSV
- 本地保存被撤回的消息并检索

## 场景标签

`语义搜索` `文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L11: **让 Claude、Codex 或 Cursor 从你的聊天记录里找原话、整理群聊、列出待办。** ChatVault 在你的电脑上为桌面聊天客户端 4.x 的记录建立索引。搜索在本机完成，没有遥测。你接入的 AI 能看到查询结
> L130: |**MCP**|默认 50 个工具，`--core-only` 为 40 个。可按需选择工具集，另有 5 个固定资源、3 个资源模板和 4 个提示词。支持 stdio、HTTP 和 SSE|
> L251: ChatVault 先把客户端的加密数据库同步成本机的解密副本，再在副本上搜索和建立索引，最后通过 MCP、REST 或命令行提供给你。解密由内置的纯 Python SQLCipher 4 实现完成。

## 星数曲线

```mermaid
xychart-beta
    title "Popcornnnnnnnn/chatvault-mcp 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 44 --> 579
    line [88, 102, 175, 535]
```

2026-12-26 88 → 2026-12-30 535（+447）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d17557697dc6` · [字段定义](../../DATASET.md)*
