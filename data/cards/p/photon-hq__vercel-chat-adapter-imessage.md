# photon-hq/vercel-chat-adapter-imessage

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/photon-hq/vercel-chat-adapter-imessage) · 组织维护

**为 Chat SDK 提供接入 iMessage 的适配器，支持云与自托管**

Chat SDK 的 iMessage 社区适配器，基于 Photon 的统一消息 SDK spectrum-ts 构建。提供两种模式：Cloud 模式通过 project ID + secret 连接 Spectrum Cloud；自托管模式连接用户自己的 @photon-ai/advanced-imessage gRPC 端点，模式由环境变量自动检测。消息接收支持签名 JSON 的 webhook（serverless 推荐）与 gateway listener 实时流。支持发送、撤回、编辑、tapback 反应、消息特效、mini-app 卡片、语音消息、聊天背景等；消息历史与线程信息查询不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模式：Spectrum Cloud 托管与自托管 gRPC 端点，环境变量自动检测
- webhook 签名验证（HMAC，拒绝未签名/过期 >5 分钟请求）与 at-least-once 投递
- 支持 tapback 反应映射、消息特效、mini-app 卡片、聊天背景、语音消息等 iMessage 特性
- 支持 DM/group 线程重建回复，多号码客户端配置

## 适用场景

- 让聊天机器人通过 iMessage 与用户对话
- 在 Vercel 等 serverless 环境用 webhook + cron 接收 iMessage 消息
- 自托管 iMessage 服务器的多号码消息接入

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: # @photon-ai/chat-adapter-imessage
> L3: iMessage community adapter for Chat SDK. Built on spectrum-ts, Photon's unified messaging SDK. Supports **cloud** (S
> L15: - **Cloud** (recommended) — connects to Spectrum Cloud with a project ID + secret. Runs anywhere.

## 星数曲线

```mermaid
xychart-beta
    title "photon-hq/vercel-chat-adapter-imessage 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `889f7f8e5625` · [字段定义](../../DATASET.md)*
