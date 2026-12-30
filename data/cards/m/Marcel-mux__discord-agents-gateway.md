# Marcel-mux/discord-agents-gateway

⭐ 3 · Python · 推送 2026-12-27 · [GitHub](https://github.com/Marcel-mux/discord-agents-gateway) · 个人维护

**通过 Discord 远程控制 Antigravity/Codex CLI 的网关**

以 Python 编写的 Discord 网关，将 Google Antigravity CLI（agy）与 OpenAI Codex CLI 接入 Discord，支持在手机或桌面的专属频道或 DM 中与 agent 会话。机制包括：每个频道持久化 conversation_id 会话、实时流式输出并按 2000 字符自动分段、用户白名单、双向文件/图片附件传递、MCP 共享记忆（SOUL/MEMORY 文件与 AGY_MEMORY.md）、SQLite FTS5 历史会话检索与压缩、/model 交互选模型、/usage 与 /quota 查看配额。通过 setup.sh 安装，提供 systemd 服务实现 7×24 后台运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Discord 频道独立持久化会话（conversation_id 保存在 state.json）
- MCP 共享记忆服务器（mcp_memory.py）支持跨会话检索与存储事实
- SQLite FTS5 历史会话搜索（/search）与会话压缩（/compact）
- 双向文件/图片附件传递，含 .env 与私钥的安全屏蔽

## 适用场景

- 在手机 Discord 上远程操控主机上的 Antigravity/Codex agent 会话
- 多服务器、多频道场景下以 @mention 模式管理多个 bot 的响应边界
- 从 Discord 直接查询历史 agent 会话并查看模型配额余量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Gateway Discord bergaya **Hermes Agent** untuk mengontrol **Google Antigravity CLI (`agy`)** dan **OpenAI Codex CLI 
> L14: - **Share Hermes `SOUL.md`, `MEMORY.md`, & `USER.md` + `AGY_MEMORY.md`**: Bisa langsung pakai persona dan memori He

## 星数曲线

```mermaid
xychart-beta
    title "Marcel-mux/discord-agents-gateway 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0204e184fa26` · [字段定义](../../DATASET.md)*
