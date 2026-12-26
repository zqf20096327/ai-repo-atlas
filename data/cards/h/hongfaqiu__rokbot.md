# hongfaqiu/rokbot

⭐ 357 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 个人维护 · 中文 README

**自托管多机器人 AI 工作区，提供六端原生客户端**

自托管的多机器人 AI 工作区：每个 bot 可配置独立 persona、Markdown 持久记忆与模型路由（API key + OAuth 热切换、最多 12 个 fallback），并可选配沙箱化 Debian Linux 桌面容器（Xvfb + noVNC + Chromium/Playwright）。客户端覆盖 Web、macOS、Windows、Linux、iOS（SwiftUI）与 Android（Jetpack Compose），提供实时语音、Interactive Canvas、插件市场、定时任务与内置 Tailcat P2P 远程访问。四种部署模式从 1C/512MB VPS 到多机算力池，控制面与执行后端分离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 bot 独立模型路由：API key + OAuth 热切换，最多 12 个有序 fallback
- boxd 沙箱 Linux 桌面容器（noVNC 实时接管，最多 8 个 Fork 桌面）
- 六端原生客户端共享同一类型化协议，含 38 种语言与二进制差分 OTA
- 内置 Tailcat P2P 加密远程访问（QR 配对，无需公网 IP）

## 适用场景

- 在自有服务器上搭建多 bot AI 团队并跨设备使用
- 让 bot 在沙箱桌面中执行浏览器与代码任务
- 通过 iOS/Android 原生 App 随时访问工作区
- 低配 VPS 上仅运行聊天/记忆/语音/Canvas（No-Box 模式）

## 场景标签

`多智能体` `浏览器自动化` `AI 助手` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L20: **RokBot** isn't another thin chat wrapper. It's a cleanroom, self-hosted **multi-bot AI operating system** built f
> L46: - **🔀 Any Model, OAuth Hot-Reload & Up to 12 Fallbacks**: Mix API keys and direct **OAuth login** (OpenAI, Claude, 
> L53: RokBot cleanly separates its control plane (`@rokbot/host`) from its execution backend (`box`), giving you **4 flex

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 41 --> 385
    line [69, 132, 195, 215, 237, 252, 265, 279, 285, 301, 311, 313, 316, 315, 318, 327, 329, 331, 333, 336, 338, 339, 340, 343, 357]
```

2026-11-28 69 → 2026-12-26 357（+288）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b029b11a60fa` · [字段定义](../../DATASET.md)*
