# hongfaqiu/rokbot

⭐ 426 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 组织维护 · 中文 README

**自托管多机器人 AI 工作区，六端原生客户端**

自托管的 multi-bot AI 工作区：每个 bot 可配置人设、Markdown 持久记忆与独立模型路由（API key + OAuth 热更新 + 最多 12 级回退），并可选挂载沙箱 Linux 桌面（noVNC 接管、Chromium/Playwright）。支持主动语音呼叫、后台非阻塞任务、屏幕演示教学、桌面 CUA 自动化、编码工作台与 MCP Bridge。控制面与执行后端分离，提供 4 种部署模式，最低 1C/512MB VPS 可跑。Web/macOS/Win/Linux/iOS/Android 六端客户端，AGPL-3.0 + 附加条款，另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 bot 人设、Markdown 记忆与独立模型路由（API key + OAuth 热更新 + 12 级回退）
- 4 种部署模式（Container Box/Host/Remote Pool/No-Box），控制面与执行后端分离
- 后台无侵入 CUA（cua-driver）与演示教学式技能录制
- 六端原生客户端（SwiftUI iOS / Jetpack Compose Android / Electron 桌面）与 MCP Bridge

## 适用场景

- 在自己服务器上搭建私有多 bot 团队并跨设备使用
- 让 bot 在沙箱 Linux 桌面里自动完成浏览器/表单操作
- 手机与桌面远程操控编码会话并共享 MCP 工具配置
- 低配 VPS 上以 No-Box 模式运行纯对话与语音

## 场景标签

`多智能体` `AI 助手` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L17:  A private, always-on AI team on your own server — with real computers, flagship polish, and six true native apps.
> L85: RokBot cleanly separates its control plane (`@rokbot/host`) from its execution backend (`box`), scaling from a tiny

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 194 --> 447
    line [215, 237, 252, 265, 279, 285, 301, 311, 313, 316, 315, 318, 327, 329, 331, 333, 336, 338, 339, 340, 343, 357, 368, 377, 420, 426]
```

2026-12-02 215 → 2026-12-31 426（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `0a94a32ecc24` · [字段定义](../../DATASET.md)*
