# Popcornnnnnnnn/wechat-mcp

⭐ 43 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Popcornnnnnnnn/wechat-mcp) · 个人维护 · 中文 README

**macOS 微信数据的 MCP 服务器：解密数据库供 AI 客户端查询**

面向 macOS 微信 4.0/4.1/4.2 的统一 MCP 服务器：纯 Python SQLCipher 4 解密器、多分片查询引擎、REST API（:8300）与防撤回监视器组成。通过 Mach VM/LLDB/Shadow/BYOK 提取数据库密钥，提供 48 个 FastMCP 工具、聊天记录/收藏/朋友圈查询、SILK 音频与 DAT 图片转换、FTS5 多模态检索、HTML 报告与隐私脱敏导出；外发消息需外接适配器并默认只读+白名单限流。需 Full Disk Access 与密钥提取，依赖 SIP 调试放宽或 shadow bootstrap。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Python SQLCipher 4 解密，无原生 C 依赖，多分片跨库查询
- 48 个 FastMCP 工具 + REST API + SSE 推送，支持 Claude Desktop/Cursor 等客户端
- FTS5 本地索引支持文本/图片 OCR/语音转写检索
- 防撤回双信号归档、隐私排除名单与 --redact 脱敏导出

## 适用场景

- 让 Claude Desktop 等 MCP 客户端查询和分析本地微信聊天记录
- 会前生成联系人背景摘要（dossier）
- 本地归档聊天记录并生成 HTML 报告导出
- 监视群聊撤回消息并留存

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11: Unified macOS WeChat (4.0 / 4.1 / 4.2) **Model Context Protocol (MCP)** server, pure-Python **SQLCipher 4** decrypt
> L26:     DEC -->|"TEMP VIEW UNION + zstd/zlib"| SERV["CLI · FastMCP (48 Tools + SSE) · REST (:8300)"]

## 星数曲线

```mermaid
xychart-beta
    title "Popcornnnnnnnn/wechat-mcp 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 29 --> 44
    line [30, 37, 38, 39, 40, 41, 43]
```

2026-12-09 30 → 2026-12-19 43（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4904e9c4fb06` · [字段定义](../../DATASET.md)*
