# leeguooooo/wechat-use

⭐ 250 · Shell · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/leeguooooo/wechat-use) · 个人维护 · 中文 README

**给 AI 助手的本机微信读写 CLI/MCP：查记录、收消息、发消息**

本机运行的微信 CLI 工具，让 Claude Code、Codex、Cursor 等 agent 和脚本读写本人登录的微信账号：查会话与聊天记录、全文搜索、实时收消息、后台发文本，数据不出本机。所有入口（CLI、MCP、HTTP Bridge、Wechaty gateway）共用后台 wechatd。依赖专用微信 4.1.9 副本与申请制激活码，仅个人研究用途；核心读写能力不开源，README 明示存在账号被封风险。macOS Apple Silicon 为完整支持，Windows x64 为实验版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、MCP、HTTP/SSE Bridge、Wechaty gateway 共用一个后台 wechatd
- 发送带回执核对（send-receipt），读取走校验过的数据库快照
- 全文搜索索引本机构建，消息图片随消息返回
- wechat-wechaty-gateway 可让现有 wechaty bot 不改代码接入

## 适用场景

- 让 agent 搜索和总结自己的微信聊天记录
- 脚本监听新消息并触发自己的处理逻辑
- 在终端里直接查、发微信消息

## 场景标签

 · 领域:个人自动化/消息接入

## 证据(README 行号)

> L16: wechat-use 让 Claude Code、Codex、Cursor 这类 agent 和你自己的脚本读写本机微信：查会话、联系人和聊天记录，全文搜索，实时收消息，在后台发消息。只读写你本人登录的微信账号里的数据，全部在本机
> L103: |MCP|支持 MCP 的客户端|stdio server：`wechat-mcp`（只读，历史、搜索、图片）；需要发送时另配 `wechat-send-mcp`|
> L64:     A["Claude Code / Codex / Cursor<br/>(skill · MCP)"]

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/wechat-use 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 247 --> 251
    line [248, 250]
```

2026-12-31 248 → 2027-01-01 250（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b0f08aa275b9` · [字段定义](../../DATASET.md)*
