# DecartAI/sdk

⭐ 23 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/DecartAI/sdk) · [官网](https://docs.platform.decart.ai/sdks/javascript) · 组织维护

**接入 Decart 实时视频模型的前端 JS SDK**

面向 JavaScript/TypeScript 开发者的 Decart 模型接入 SDK：提供实时视频变换（LiveKit 承载的 WebRTC 连接、前摄镜像、远端音频同步）、fast 模式选项、连接重试与并发会话上限处理、观看者订阅 token、连接质量预检与会内质量信号（含 glass-to-glass 延迟测量）、视频生成队列 API，以及客户端短时 token 铸造与 JWKS 离线校验。经 npm/pnpm/yarn 安装，文档托管于 docs.platform.decart.ai。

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

- 实时视频变换：LiveKit 承载的 WebRTC 连接与远端音视频同步
- 连接重试（指数退避）与并发会话限制处理（1013/session_limit）
- 连接质量双层报告：网络预检、会内 WebRTC 统计与 glass-to-glass 延迟
- 客户端短时 token（60s 默认过期）与 JWKS 离线校验

## 适用场景

- 网页端摄像头画面的实时风格化/换装变换
- 让观众通过 subscribeToken 接收主播处理后的视频流
- 服务端提交视频生成任务并轮询结果
- 服务端铸造短时客户端 token 避免下发 API key

## 场景标签

 · 领域:AI 模型接入工具/前端 SDK

## 证据(README 行号)

> L3: A JavaScript SDK for Decart's models.
> L24: Realtime connections are LiveKit-backed in the SDK. Existing client usage stays the same: provide a

## 星数曲线

```mermaid
xychart-beta
    title "DecartAI/sdk 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-24 23 → 2026-12-23 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3feb36d79e7d` · [字段定义](../../DATASET.md)*
