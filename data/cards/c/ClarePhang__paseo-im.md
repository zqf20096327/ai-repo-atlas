# ClarePhang/paseo-im

⭐ 4 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ClarePhang/paseo-im) · 个人维护 · 中文 README

**把 12 个 IM 渠道接入 Paseo agent 的桥接插件**

一个 Paseo 插件，将飞书、微信、企业微信、钉钉、QQ、Slack、Telegram、Discord、WhatsApp、iMessage、Matrix 共 12 个 IM 渠道桥接到绑定的 Paseo agent，回复以各渠道原生形态（流式卡片、消息编辑、输入指示器、分块文本）送回。每个连接运行一个渠道适配器守护进程，负责传输、入站消息规范化与平台 API 发送；桥接层处理访问策略、路由、会话序列化、超时重投与防重放。要求 Paseo 0.16.0+，以 TypeScript 源码发布并经 `paseo plugin add` 安装。微信与 iMessage 走非官方协议，存在稳定性与账号风险；iMessage 仅限 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 IM 渠道集成于单一插件，支持凭据配置或扫码配对
- 按平台提供原生进度回复（流式卡片、消息编辑、typing 指示器）
- 访问白名单、群准入、乐观锁、防重放与超时重投等路由安全机制
- 每会话工作区可为独立 agent 指定 provider/model/mode/系统提示词

## 适用场景

- 从任意打开的 IM 应用与同一个 Paseo agent 对话
- 给每个 IM 会话配置独立 workspace agent 与模型
- 对群聊准入与触发方式做访问控制

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: **Connect 12 IM channels to Paseo agents.** Send a message from Feishu (Lark), WeChat, DingTalk, WeCom (bot), WeCom
> L59: Each connection runs a channel adapter in the plugin's daemon process: it holds the transport (long polling, WebSoc

## 星数曲线

```mermaid
xychart-beta
    title "ClarePhang/paseo-im 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `77d31051d950` · [字段定义](../../DATASET.md)*
