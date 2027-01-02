# dzianisv/opencode-mobile

⭐ 402 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dzianisv/opencode-mobile) · [官网](https://agentlabs.cc/opencode) · 组织维护

**手机上控制自托管 opencode 编码 agent 的安卓客户端**

基于 React Native/Expo 的安卓客户端，通过 opencode 开放 HTTP+SSE API 连接用户自托管的 opencode 服务器，实现会话浏览与创建、逐 token 流式聊天、diff 查看器、工具调用审批、多连接管理（局域网/Cloudflare Tunnel/ngrok/Tailscale）以及生物识别解锁。模型调用由服务器端完成，应用不接触用户 API key，代码与对话不经第三方代理。MIT 许可，无功能门槛；iOS 暂不可用。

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

- 支持多服务器连接：局域网、Cloudflare Tunnel、ngrok、Tailscale
- 工具调用审批 UI：agent 执行前可批准或拒绝
- token 级流式响应与逐文件 diff 查看
- 凭据经 expo-secure-store 存于 Android Keystore

## 适用场景

- 出门在外用手机查看并推进编码会话
- 远程审批 agent 的工具调用与文件改动
- 通过 Tailscale 从手机接入家中/办公电脑上的编码环境

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **The open-source Android client for the opencode AI coding agent.**
> L99: OpenCode Mobile is a thin client. It speaks the opencode HTTP + SSE API: listing sessions, sending messages, stream

## 星数曲线

```mermaid
xychart-beta
    title "dzianisv/opencode-mobile 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 355 --> 406
    line [359, 363, 365, 368, 369, 374, 379, 380, 382, 383, 384, 386, 385, 387, 388, 389, 390, 393, 395, 396, 401, 402, 402]
```

2026-12-04 359 → 2027-01-02 402（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `df58c8b714ca` · [字段定义](../../DATASET.md)*
