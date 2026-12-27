# Popcornnnnnnnn/chatvault-mcp

⭐ 102 · Python · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Popcornnnnnnnn/chatvault-mcp) · 个人维护 · 中文 README

**让 AI 在本地读取、检索和总结桌面聊天客户端 4.x 记录的 MCP 服务**

在用户自己的电脑上同步并解密桌面聊天客户端 4.x 的本地加密数据库（内置纯 Python SQLCipher 4 实现），在解密副本上建立索引，通过 MCP（50/40 个工具，支持 stdio/HTTP/SSE）、REST API 和 CLI 提供给 Claude Code、Codex、Cursor 等 AI 客户端调用。功能覆盖全局/语义搜索、上下文与回复串、防撤回、图片/语音/文件内容提取、朋友圈与收藏检索、待办整理、HTML 报告与多格式导出。默认只读，发送消息、防撤回、语义搜索等需手动开启；提供隐藏名单、脱敏、防提示词注入等隐私机制。macOS 为主力平台，Windows/Linux 处于测试阶段，需自备数据库密钥。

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

- 本地解密与检索：内置纯 Python SQLCipher 4 解密，无遥测
- 50/40 个 MCP 工具，另有 8 资源与 4 提示词，支持 stdio/HTTP/SSE
- 语义搜索向量由本机 Ollama 或兼容服务生成，语音可用本机 Whisper 转写
- 多账号全链路隔离与故障关闭防串号校验

## 适用场景

- 让 AI 查找、整理和总结自己的聊天记录与未读消息
- 会面前自动汇总与某人的私聊、共同群和朋友圈
- 导出聊天数据为 Obsidian、HTML、CSV 或 JSONL 归档
- 按关键词规则对新消息触发通知或本机 Webhook

## 场景标签

`语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11: **让 AI 帮你查、整理和总结自己的聊天记录。** ChatVault 在你自己的电脑上读取桌面聊天客户端 4.x 的本地数据，再交给 Claude、Codex、Cursor 等 AI 工具使用。
> L95: |**MCP**|默认 50 个工具，精简模式 40 个，另有 8 个资源和 4 个提示词。支持 stdio、HTTP 和 SSE|
> L220: ChatVault 先把客户端的加密数据库同步成本机的解密副本，再在副本上搜索和建立索引，最后通过 MCP、REST 或命令行提供给你。解密由内置的纯 Python SQLCipher 4 实现完成。

## 星数曲线

```mermaid
xychart-beta
    title "Popcornnnnnnnn/chatvault-mcp 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 87 --> 103
    line [88, 102]
```

2026-12-26 88 → 2026-12-27 102（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `43a5646e8293` · [字段定义](../../DATASET.md)*
