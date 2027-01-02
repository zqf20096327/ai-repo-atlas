# leeguooooo/wechat-use

⭐ 252 · Shell · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/leeguooooo/wechat-use) · 个人维护 · 中文 README

**让 AI agent 在本机读取、搜索和发送微信消息的 CLI/MCP 工具**

提供 CLI、MCP server、HTTP/SSE bridge 和 Wechaty gateway 四类入口，共用一个本机后台进程，让 Claude Code、Codex、Cursor 等 agent 及自建脚本查会话、联系人、聊天记录，做全文搜索，实时收消息并在后台发送。数据全部在本机处理，读取走校验过的数据库快照，发送附回执核验。macOS 仅支持 Apple Silicon 的微信 4.1.9 专用副本，Windows x64 为实验版且功能受限。使用前需申请激活码，仅限个人研究用途，README 明确账号有被限制或封号的风险。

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

- CLI、MCP、HTTP Bridge、Wechaty gateway 共用同一本机后台
- 读取前拍数据库快照并校验，全文索引建在本机
- 发送带回执核验，结果不确定时不自动重发
- 通过 Cloudflare Tunnel 可暴露给远程调用方

## 适用场景

- 让 agent 汇总某个群最近几天的聊天内容
- 在全部聊天里全文搜索一句话并限定会话
- 从自己的脚本监听新消息并触发处理流程
- 现有 wechaty bot 不改代码接到本机微信上

## 场景标签

 · 领域:AI agent 工具/消息自动化

## 证据(README 行号)

> L16: wechat-use 让 Claude Code、Codex、Cursor 这类 agent 和你自己的脚本读写本机微信：查会话、联系人和聊天记录，全文搜索，实时收消息，在后台发消息。只读写你本人登录的微信账号里的数据，全部在本机
> L68: - **所有入口共用一个后台。** CLI、MCP、HTTP Bridge 和 Wechaty gateway 都连本机的 `wechatd`，装一次、一个激活码，全都能用。
> L102: |Agent skill|Claude Code / Codex / Cursor|先装 CLI，再 `npx skills add leeguooooo/wechat-use -y -g`，agent 读 SKILL.md 学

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `53b259e7763d` · [字段定义](../../DATASET.md)*
