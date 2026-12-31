# DFanso/key-vault-for-llm

⭐ 16 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/DFanso/key-vault-for-llm) · 个人维护

**AI agent 的本地密钥代理：让模型用凭证而不见到凭证**

kv 是运行在本机的加密保险库与 MCP stdio 服务器：把 API token、数据库连接串、环境变量、文件等存为命名句柄，agent 只能引用句柄名称，由 kv 代为完成 HTTP 请求、程序执行、Postgres/Redis 查询，并从返回内容中擦除密钥（含 base64/hex/URL 编码等形式）。句柄带策略（auto/ask/deny、主机、方法、程序、只读），ask 模式经 TUI/托盘/通知逐次审批；提供审计日志、跨用户密封分享、Touch ID 与 Windows Hello 解锁。单二进制，支持 macOS/Windows/Linux，面向使用 Claude Code、Cursor 等 MCP 客户端的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 句柄机制：agent 只见名称，密钥存于本机加密库，返回内容强制擦除
- MCP 工具集：http_request/exec/db_query/db_connect 等，均不返回密钥值
- 按句柄策略审批（auto/ask/deny），支持 TUI、托盘与桌面通知
- 密钥密封分享与全程无值的审计日志

## 适用场景

- 让编码 agent 调用 GitHub/OpenAI 等 API 而不暴露 token
- 允许 agent 查询生产数据库但限制只读并留审计
- 通过聊天安全地把密钥交给同事的保险库

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Let AI coding agents use your API keys, tokens and database passwords
> L9:  MCP stdio server
> L44: - **Works with any MCP client:** Claude Code, Cursor, Codex, Windsurf, VS Code

## 星数曲线

```mermaid
xychart-beta
    title "DFanso/key-vault-for-llm 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 9 --> 17
    line [10, 11, 13, 14, 15, 16, 16]
```

2026-12-12 10 → 2026-12-31 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `815e1d9a0c48` · [字段定义](../../DATASET.md)*
