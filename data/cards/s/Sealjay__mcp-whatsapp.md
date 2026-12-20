# Sealjay/mcp-whatsapp

⭐ 33 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Sealjay/mcp-whatsapp) · [官网](https://sealjay.com) · 个人维护

**把个人 WhatsApp 账号暴露为 MCP 工具的 Go 单二进制服务器**

基于 whatsmeow 库实现的 MCP 服务器：以单个常驻进程连接个人 WhatsApp 账号，维护本地 SQLite 消息缓存，并向多个 MCP 客户端提供 45–49 个工具，覆盖消息读写、群组管理、投票、媒体、隐私等操作。通过手机扫码或手机号配对，支持全量历史同步、消息回填、只读模式与带鉴权的远程媒体传输适配器。需 Go 1.26+ 源码构建（CGO），音频转写为可选外呼服务。项目声明与 Meta/WhatsApp/whatsmeow 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制常驻进程服务多个 MCP 客户端，本地 SQLite 缓存
- 45–49 个工具：消息收发、群组、投票、媒体、隐私，含只读模式
- 扫码/手机号配对，支持全量历史同步与消息回填（带冷却限速）
- 可选的 bearer 鉴权远程媒体传输适配器与限时下载链接

## 适用场景

- 让 Claude Code、Cursor 等 MCP 客户端代为收发和管理 WhatsApp 消息
- 本地缓存并搜索个人聊天记录、联系人
- 通过 MCP 下载或转发聊天中的媒体附件

## 场景标签

 · 领域:LLM 基础设施/MCP 工具集成

## 证据(README 行号)

> L12: Use this MCP server to search cached conversations, send messages and manage groups through your WhatsApp account. 
> L27: - An MCP client that can reach an HTTP MCP endpoint, directly or through a bridge (Claude Code, Cursor, Claude Desk
> L153: |Full access (`serve`)|45 tools|49 tools|

## 星数曲线

```mermaid
xychart-beta
    title "Sealjay/mcp-whatsapp 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20"]
    y-axis "stars" 23 --> 34
    line [24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 33]
```

2026-11-21 24 → 2026-12-20 33（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a0c331cb8fe2` · [字段定义](../../DATASET.md)*
