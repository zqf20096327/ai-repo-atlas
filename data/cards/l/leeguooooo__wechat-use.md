# leeguooooo/wechat-use

⭐ 250 · Shell · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/leeguooooo/wechat-use) · 个人维护 · 中文 README

**让 AI agent 在本机查、收、发微信消息的 CLI 与 MCP 工具**

wechat-use 提供 CLI、MCP、HTTP/SSE Bridge 和 Wechaty gateway 等入口，全部连接本机后台 `wechatd`，让 Claude Code、Codex、Cursor 等 agent 和脚本查询会话、联系人和聊天记录，做全文搜索、实时收消息、后台发消息并核对发送回执。数据只在本机处理，不上云，不使用 iPad 协议。macOS 版需申请激活码，仅限个人研究用途；核心的读取、发送、登录兼容能力不开源。README 明确警告账号有被限制或封号的风险，重要账号不要使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、MCP、HTTP Bridge、Wechaty gateway 共用同一本机后台，一次激活全部可用
- 读取前拍数据库快照校验，发送有回执，结果不确定时不自动重发
- 支持按需开启的消息监听与本机全文索引搜索，图片随消息返回
- 提供 wechat-wechaty-gateway，现有 wechaty bot 代码可不经修改接入

## 适用场景

- 让 agent 翻某个群最近两天聊了什么
- 在全部聊天里全文搜索一句话并限定会话
- 消息一到就交给自己的脚本处理
- 从脚本或 agent 里后台发送消息并核对送达

## 场景标签

 · 领域:桌面/消息自动化工具

## 证据(README 行号)

> L16: wechat-use 让 Claude Code、Codex、Cursor 这类 agent 和你自己的脚本读写本机微信：查会话、联系人和聊天记录，全文搜索，实时收消息，在后台发消息。只读写你本人登录的微信账号里的数据，全部在本机
> L100: |入口|适合|怎么用|
> L64:     A["Claude Code / Codex / Cursor<br/>(skill · MCP)"]

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/wechat-use 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 247 --> 251
    line [248, 250, 250]
```

2026-12-31 248 → 2027-01-02 250（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dbb90b0a48da` · [字段定义](../../DATASET.md)*
