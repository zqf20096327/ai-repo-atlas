# PlutoKeating/dsh-lark-bot

⭐ 45 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/PlutoKeating/dsh-lark-bot) · [官网](https://dsh-lark-bot.plutokeating.beer) · 组织维护 · 中文 README

**把 DeepSeek Harness 接入飞书的扫码即用桥接 bot**

以 dsh 插件形式提供的飞书/Lark 桥接工具：走飞书 WebSocket 出站长连接，免公网 IP、域名、服务器与内网穿透，支持 Linux/macOS/Windows。用户扫码绑定后在手机、群聊、话题里指挥本机 coding agent，功能覆盖流式过程卡片、并行多任务与 git worktree 会话隔离、多角色 Agent、跨会话通知、对话内模型/密钥管理，以及 dsh 崩溃后仍可回复的安全网守护。需本机已装 dsh 并配置 DEEPSEEK_API_KEY，Node.js 24/26 运行时。AGPL-3.0，商用/SaaS/闭源二开需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 飞书 WebSocket 长连接接入，免公网 IP/域名/服务器
- 安全网守护：dsh 崩溃后飞书仍可回复并可 /safemode 自愈
- 并行多任务、每会话隔离 git worktree 工作区
- 对话内 /config 卡片切换供应商与热更新密钥

## 适用场景

- 在手机飞书里远程指挥本机 coding agent 写代码
- 同一群聊并行跑多个隔离的开发任务
- 跨群/私聊推送任务完成与审批通知

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L21: 让 DeepSeek Harness 成为你飞书里的一员，在手机、群聊、话题里直接指挥本机 coding agent。
> L113: - **DeepSeek Harness（`dsh`）**：已验证 **0.3.0-rc.4**（2026-12-22），经官方 `@deepseek-ai/dsh-sdk-client` 接入；锁定版本与升级政策见 `docs

## 星数曲线

```mermaid
xychart-beta
    title "PlutoKeating/dsh-lark-bot 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-11-24 45 → 2026-12-23 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `64d7fb9f24c2` · [字段定义](../../DATASET.md)*
