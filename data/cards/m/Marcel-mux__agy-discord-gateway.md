# Marcel-mux/agy-discord-gateway

⭐ 3 · Python · 推送 2026-12-08 · [GitHub](https://github.com/Marcel-mux/agy-discord-gateway) · 个人维护

**从 Discord 远程控制 Antigravity CLI 的 Python 网关**

以 Discord bot 形式转发消息到本机的 Google Antigravity CLI（`agy`），并将流式输出回传到 Discord。每个频道维护独立 `conversation_id` 持久会话，支持多服务器 @mention 模式与漏消息回填、文件/图片附件转发、FTS5 数据库的历史会话搜索与压缩、模型选择下拉、Gemini/Claude/GPT 配额查询。提供用户白名单安全限制，通过 setup.sh 安装，可用 systemd 服务后台常驻。前提是主机已安装并登录 `agy` CLI。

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

- 每个 Discord 频道对应独立持久会话（conversation_id 存于 state.json）
- MCP 记忆服务器支持跨会话检索旧会话与保存事实
- SQLite FTS5 历史搜索（/search）与会话压缩（/compact）
- 实时流式输出并按 2000 字符自动分段

## 适用场景

- 在手机 Discord 上远程操控家里机器上的 Antigravity agent
- 多服务器/多频道各自维持连续对话上下文
- 检索和压缩长期会话历史以控制上下文长度

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L3: Gateway Discord bergaya **Hermes Agent** untuk mengontrol **Google Antigravity CLI (`agy`)** langsung dari Discord (
> L12: - **Share Hermes `SOUL.md`, `MEMORY.md`, & `USER.md` + `AGY_MEMORY.md`**: Bisa langsung pakai persona dan memori He

## 星数曲线

```mermaid
xychart-beta
    title "Marcel-mux/agy-discord-gateway 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `911eadf0064c` · [字段定义](../../DATASET.md)*
