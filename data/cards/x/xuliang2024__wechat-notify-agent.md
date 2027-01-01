# xuliang2024/wechat-notify-agent

⭐ 463 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/xuliang2024/wechat-notify-agent) · [官网](https://botcall.me) · 个人维护

**自托管企业微信通知网关：一条 HTTP 让 AI Agent 消息推到个人微信**

基于 Starlette + PostgreSQL 的自托管消息推送网关，通过企业微信官方通道（自建应用或群机器人 Webhook）将 HTTP 请求转发为个人微信弹窗。工程机制包括：跨 Worker 串行复用 access_token、SKIP LOCKED 异步队列、Idempotency-Key 幂等防重、指数退避重试、单接收人 20 条/分钟限流、AES-256-GCM 密钥加密，以及把企业微信 errcode 翻译为可执行修复建议的错误契约。MIT 开源，支持 Docker Compose 自托管与公益体验站 botcall.me 两种使用方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双通道支持：企业微信自建应用与群机器人 Webhook（含 SSRF 域名校验）
- 完整投递状态机与 Idempotency-Key 幂等、退避重试、15 分钟防重
- 面向 Agent 的错误契约：errcode 翻译为 code/message/fix 结构
- 仅依赖 Python + PostgreSQL，无需 Redis 或独立 MQ

## 适用场景

- Claude Code / Cursor 长任务跑完或等待确认时推微信提醒
- 深度学习训练结束或异常时推送结果
- CI/CD 部署回执与服务器监控告警统一转发
- 作为 Server酱 / PushPlus 的自托管替代，集中管理多项目推送

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: AI Agent 跑完长任务、模型训练结束、CI/CD 完成部署、服务器触发告警或业务工单催办，结果往往散落在终端和各个后台里。**WeCom Notify** 借由企业微信官方通道（无需公众号，个人免营业执照即可免费注册），把「
> L46: - **双通道支持**：支持**企业微信自建应用**（按 `userid` 或 `@all` 直达个人微信）与**企业微信群机器人 Webhook**（严格校验 `qyapi.weixin.qq.com` 域名防 SSRF）。
> L125: ### 方式一：控制台一键复制给 Agent（最省事）

## 星数曲线

```mermaid
xychart-beta
    title "xuliang2024/wechat-notify-agent 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 226 --> 530
    line [251, 258, 394, 505, 491, 494, 495, 496, 461, 463, 459, 460, 461, 462, 463, 463]
```

2026-12-03 251 → 2027-01-01 463（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `090cf0d19c04` · [字段定义](../../DATASET.md)*
