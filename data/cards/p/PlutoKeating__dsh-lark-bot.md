# PlutoKeating/dsh-lark-bot

⭐ 47 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/PlutoKeating/dsh-lark-bot) · [官网](https://dsh-lark-bot.plutokeating.beer) · 个人维护 · 中文 README

**把 DeepSeek Harness coding agent 接入飞书的扫码桥接插件**

作为 dsh 的标准 profile bundle 插件，通过飞书 WebSocket 长连接把本机 DeepSeek Harness 接入飞书私聊/群聊/话题，无需公网 IP、域名或内网穿透。提供流式过程卡、并行多任务与会话隔离、多角色 Agent、计划审批门禁、跨会话通知，以及对话内的模型/供应商/密钥管理卡片；内置「安全网守护」在 dsh 崩溃后仍可回复并自愈。前置要求本机已装 dsh 并配置 DEEPSEEK_API_KEY，Node.js 24.22.3+/26.13.1+，经官方 dsh-sdk-client 接入，已验证 dsh 0.3.0-rc.4。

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

- 扫码 30 秒绑定飞书，WebSocket 出站长连接免公网服务器
- 安全网守护：dsh 崩溃后飞书仍回复，/safemode 自愈并恢复排队任务
- 并行多任务、多角色 Agent（PM/开发/文档）与计划审批门禁
- /config 卡片对话内切换供应商、热更新密钥

## 适用场景

- 在手机飞书里远程指挥本机的 coding agent
- 一个项目一个群，多任务并行且会话隔离
- 团队通过群聊 @bot 协作推进开发任务
- 把任务完成/失败通知转发到 Telegram/企业微信

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L21: 让 DeepSeek Harness 成为你飞书里的一员，在手机、群聊、话题里直接指挥本机 coding agent。
> L117: - **DeepSeek Harness（`dsh`）**：已验证 **0.3.0-rc.4**（2026-12-22），经官方 `@deepseek-ai/dsh-sdk-client` 接入；锁定版本与升级政策见 `docs
> L131: - **许可证**：GNU AGPL-3.0（见 `LICENSE`）。开源可自托管，个人 / 内部使用免费；**商用 / SaaS / 闭源二开需另行授权**。

## 星数曲线

```mermaid
xychart-beta
    title "PlutoKeating/dsh-lark-bot 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 44 --> 48
    line [45, 46, 47, 47]
```

2026-11-30 45 → 2026-12-29 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `db527e2cf3cc` · [字段定义](../../DATASET.md)*
