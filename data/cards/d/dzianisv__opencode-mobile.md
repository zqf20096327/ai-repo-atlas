# dzianisv/opencode-mobile

⭐ 386 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dzianisv/opencode-mobile) · [官网](https://agentlabs.cc/opencode) · 组织维护

**Android 手机客户端：远程操控自建 opencode AI 编码 agent**

面向 opencode AI 编码 agent 的开源 Android 客户端（React Native/Expo 构建，MIT 许可）。本身是瘦客户端，通过 opencode 的 HTTP+SSE API 实现会话列表、消息发送、token 流式回复与文件变更事件订阅；所有模型调用由用户自建服务器处理，API key 由服务器持有。支持多服务器连接（局域网、Cloudflare Tunnel、ngrok、Tailscale），提供 diff 查看、工具调用审批、生物识别解锁、离线演示模式。安装渠道为 Google Play、F-Droid 自托管仓库与直接 APK，仅支持 Android 7.0+，无 iOS 版本。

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

- 通过 opencode HTTP+SSE API 流式展示 agent 回复与文件变更
- 工具调用执行前的审批/拒绝 UI 与逐文件 diff 查看
- 多服务器连接管理：局域网、Cloudflare Tunnel、ngrok、Tailscale
- 离线演示模式无需服务器即可回放完整 bug 修复流程

## 适用场景

- 在手机上查看并批准自建 opencode agent 的代码修改
- 通过 Tailscale 从外部网络远程操控家里/公司的编码会话
- 向团队成员演示 AI agent 修复 bug 的完整过程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The open-source Android client for the opencode AI coding agent.**
> L99: OpenCode Mobile is a thin client. It speaks the opencode HTTP + SSE API: listing sessions, sending messages, stream
> L103: │         OpenCode Mobile             │

## 星数曲线

```mermaid
xychart-beta
    title "dzianisv/opencode-mobile 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 319 --> 392
    line [325, 326, 327, 332, 336, 341, 350, 353, 354, 357, 359, 363, 365, 368, 369, 374, 379, 380, 382, 383, 384, 386]
```

2026-11-21 325 → 2026-12-20 386（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ba895a52e861` · [字段定义](../../DATASET.md)*
