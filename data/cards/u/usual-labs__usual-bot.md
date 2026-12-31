# usual-labs/usual-bot

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/usual-labs/usual-bot) · [官网](https://github.com/usual-labs/usual-bot/releases/latest) · 组织维护

**为 Hermes Bot 提供的原生 Mac/iPhone 聊天客户端**

面向运行 Hermes gateway 的用户提供的原生消息客户端：将每个 Bot 呈现为联系人，支持一对一 Bot Chat 与多 Bot 群聊房间、内联审批 Bot 的命令执行请求、/goal 目标跟进、/bg 后台任务、/btw 侧问、语音通话与听写。macOS/iOS 版经 TestFlight beta 分发，也可用 Xcode 从源码构建；另有 Docker 镜像形式的 Web 版供 Windows/Linux/Android 浏览器使用。依赖用户自建并开启 Webapp 的 Hermes gateway，且需配置登录方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 Bot 一个持续会话，群聊为房间，@name 定向呼叫
- 内联审批 Bot 命令（一次/本聊天/总是/拒绝），敏感信息掩码输入
- /btw 侧问、/goal 目标、/bg 后台任务与推送通知
- 语音通话使用端侧语音、gateway 语音提供方或 GPT-Live

## 适用场景

- 在 Mac/iPhone 上与自建 Hermes gateway 的 Bot 聊天并审批其命令
- 多个 Bot 在房间里协作回答，通过 @ 定向提问
- 通过 Docker 在 Windows/Linux/Android 浏览器上自托管使用

## 场景标签

`聊天机器人` `AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L6:  A native messenger for Mac and iPhone, and a self-hosted one for the web.
> L20: Usual Bot connects to the Hermes gateway you already run and works with Hermes
> L147: - **A Hermes gateway** with its Webapp on (`webapp.enabled`, port 9120), reachable from your

## 星数曲线

```mermaid
xychart-beta
    title "usual-labs/usual-bot 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 26
    line [16, 17, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-12-02 16 → 2026-12-31 25（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9e75bc519ea3` · [字段定义](../../DATASET.md)*
