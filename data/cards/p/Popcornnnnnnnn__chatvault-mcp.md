# Popcornnnnnnnn/chatvault-mcp

⭐ 102 · Python · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Popcornnnnnnnn/chatvault-mcp) · 个人维护 · 中文 README

**桌面聊天记录本机解密归档与检索的 MCP 服务器**

面向 macOS 与 Windows（Phase 1）的 Desktop Chat 4.x 本机数据工具：纯 Python 实现 SQLCipher 4 解密，提供聊天/联系人/朋友圈/收藏的读取、增量同步、SQLite FTS5 与本地向量的混合检索、媒体 OCR 与语音转写导出、防撤回恢复、多账号隔离，以及带白名单与配额的默认关闭的外发通道。以 48/38 个 FastMCP 工具、REST API（:8300）与 CLI 形式提供，全部数据保留本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Python SQLCipher 4 解密与多分片聊天读取
- FTS5 + 本地 Ollama/OpenAI 向量的 RRF 混合搜索
- 48/38 个 FastMCP 工具与 bearer 鉴权 REST API
- fail-closed 隐私范围与多账号运行时隔离

## 适用场景

- 把本地聊天记录作为知识源接入 MCP 客户端进行检索问答
- 对已导出的聊天记录做 HTML/Obsidian/CSV 归档导出
- 恢复已撤回消息在本工具的读取与导出视图

## 场景标签

`RAG` `语音识别` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L11: On-device chat archive, decryption, and retrieval MCP server for Desktop Chat 4.x — pure-Python SQLCipher 4 decrypt
> L40: |**MCP and REST**|48 FastMCP tools (or 38 with `--core-only`), native MCP Resources and Prompts, SSE push (`:8301`)


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `59ecb93d47f7` · [字段定义](../../DATASET.md)*
