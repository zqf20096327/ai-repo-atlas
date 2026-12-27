# hongfaqiu/rokbot

⭐ 377 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 组织维护 · 中文 README

**自托管多 Bot AI 工作空间，六端客户端接入多模型**

自托管的多 Bot AI 工作空间：每个 Bot 可配置独立 persona、Markdown 持久记忆与专属模型路由（API key + OAuth 热加载 + 最多 12 个 fallback）。控制面与执行后端分离，提供四种部署模式（容器沙箱/宿主机/远程池/No-Box），沙箱内运行 Debian 桌面与 Chromium/noVNC。支持实时语音、交互画布、插件平台与 P2P 远程访问，客户端覆盖 Web、Electron 桌面、SwiftUI iOS 与 Jetpack Compose Android。AGPL-3.0 许可，另提供商业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Bot 独立模型路由：API key + OAuth 热加载 + 最多 12 个 fallback
- boxd 沙箱 Linux 桌面：Chromium/Playwright、最多 8 个并发 Fork、noVNC 接管
- 四种部署模式（容器/宿主机/远程池/No-Box），核心能力在所有模式可用
- 六端原生客户端共享同一类型化协议，支持 38 种语言与二进制差分 OTA

## 适用场景

- 在自有服务器上私有化部署多 Bot AI 团队
- 给每个 Bot 配置不同 persona 与持久记忆协同工作
- 让 Bot 在沙箱 Linux 桌面中操作浏览器完成任务
- 通过 P2P 加密通道远程访问自家部署

## 场景标签

`多智能体` `浏览器自动化` `AI 助手` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16:  A private, always-on AI team on your own server — with real computers, flagship polish, and six true native apps.
> L18: **RokBot** isn't another thin chat wrapper. It's a cleanroom, self-hosted **multi-bot AI operating system** built f
> L61: RokBot cleanly separates its control plane (`@rokbot/host`) from its execution backend (`box`), scaling from a tiny

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 40 --> 397
    line [69, 132, 195, 215, 237, 252, 265, 279, 285, 301, 311, 313, 316, 315, 318, 327, 329, 331, 333, 336, 338, 339, 340, 343, 357, 368]
```

2026-11-28 69 → 2026-12-27 368（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8b600eec4f5b` · [字段定义](../../DATASET.md)*
