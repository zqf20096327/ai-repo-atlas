# dzianisv/opencode-mobile

⭐ 368 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dzianisv/opencode-mobile) · [官网](https://agentlabs.cc/opencode) · 组织维护

**自托管 opencode 编码 agent 的开源安卓客户端，手机上运行 AI 编码会话**

React Native/Expo 构建的 Android 应用，作为 opencode AI 编码 agent 的瘦客户端：通过 opencode 的 HTTP + SSE API 列出/创建/恢复编码会话、流式发送消息、查看文件变更 diff，并在 agent 执行工具调用前审批。支持多服务器连接（局域网、Cloudflare Tunnel、ngrok、Tailscale），凭据存于 Android Keystore，支持生物识别解锁。模型调用由用户自托管的服务器处理，应用不代理代码或对话。提供离线演示模式。需自行运行 opencode 服务器；无 iOS 版本。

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

- 多连接管理：局域网、Cloudflare Tunnel、ngrok、Tailscale 接入自托管 opencode 服务器
- token 级流式聊天与文件变更 diff 查看
- 工具调用审批 UI：执行前批准或拒绝
- 离线演示模式无需服务器即可观看 bug 修复流程

## 适用场景

- 在手机上通过 Tailscale 连接自己的 opencode 服务器继续编码会话
- 远程审批 agent 的工具调用并查看代码 diff
- 离线演示了解 AI 编码 agent 的工作流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The open-source Android client for the opencode AI coding agent.**
> L99: OpenCode Mobile is a thin client. It speaks the opencode HTTP + SSE API: listing sessions, sending messages, stream

## 星数曲线

```mermaid
xychart-beta
    title "dzianisv/opencode-mobile 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 239 --> 379
    line [250, 295, 303, 308, 309, 313, 314, 318, 319, 322, 325, 326, 327, 332, 336, 341, 350, 353, 354, 357, 359, 363, 365, 368]
```

2026-11-07 250 → 2026-12-07 368（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `e85b0b39e1d4` · [字段定义](../../DATASET.md)*
