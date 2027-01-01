# dzianisv/opencode-mobile

⭐ 402 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dzianisv/opencode-mobile) · [官网](https://agentlabs.cc/opencode) · 组织维护

**在手机上运行 opencode AI 编码代理会话的 Android 客户端**

OpenCode Mobile 是一个 Android 移动客户端（React Native/Expo 构建），通过 opencode 的 HTTP+SSE API 连接用户自托管的 opencode 服务器，支持浏览/创建/恢复编码会话、逐 token 流式聊天、diff 查看、工具调用审批。支持局域网、Cloudflare Tunnel、ngrok 或 Tailscale 多种连接方式，多连接管理与生物识别解锁。提供离线演示模式；无 iOS 版本，IzzyOnDroid 提交尚待审。模型调用由服务器处理，客户端不代理代码或对话。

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

- 通过 opencode HTTP+SSE API 连接自托管服务器，支持流式聊天与工具调用审批
- 多连接管理：局域网、Cloudflare Tunnel、ngrok、Tailscale
- 离线演示模式，无需服务器即可查看 bug 修复流程演示
- 凭据经 expo-secure-store 存储于 Android Keystore，支持生物识别解锁

## 适用场景

- 在手机上查看并审批 AI 编码代理的代码修改
- 外出时通过 Tailscale 远程连接自己的 opencode 服务器继续编码会话
- 安装后无需服务器先用演示模式了解代理工作流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The open-source Android client for the opencode AI coding agent.**
> L99: OpenCode Mobile is a thin client. It speaks the opencode HTTP + SSE API: listing sessions, sending messages, stream
> L39: OpenCode Mobile is a React Native / Expo app that brings the power of the opencode AI coding agent to your phone. C

## 星数曲线

```mermaid
xychart-beta
    title "dzianisv/opencode-mobile 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 353 --> 406
    line [357, 359, 363, 365, 368, 369, 374, 379, 380, 382, 383, 384, 386, 385, 387, 388, 389, 390, 393, 395, 396, 401, 402]
```

2026-12-03 357 → 2027-01-01 402（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c77ff3540498` · [字段定义](../../DATASET.md)*
