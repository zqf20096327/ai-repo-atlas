# hongfaqiu/rokbot

⭐ 433 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 组织维护 · 中文 README

**自托管多机器人 AI 工作区，六端原生客户端可用**

RokBot 是一个自托管的多机器人 AI 工作区，控制平面（@rokbot/host）与执行后端（box）分离，支持本地容器、宿主机、远程机器池与 No-Box 四种部署模式。每个机器人可配置独立人设、Markdown 持久记忆与模型路由（API key + OAuth 2.1 热重载，最多 12 级回退）。客户端覆盖 Web、Electron 桌面、SwiftUI iOS 与 Jetpack Compose Android。提供实时语音、屏幕视觉 CallBar、后台 CUA、MCP Bridge、Teach by Demo 与插件市场。许可为 AGPL-3.0-or-later 附加 No Claude 条款，另有商业授权。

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

- 自托管四种部署模式（容器/宿主机/远程池/No-Box），核心 AI 能力各模式均可用
- 模型路由支持 API key 与 OAuth 2.1 DCR 混合，最多 12 级回退
- 六端客户端：Web、macOS/Windows/Linux、原生 iOS 与 Android，38 种语言
- 内置基准测试套件（bench:host / bench:arch / bench:competitor）

## 适用场景

- 在自己服务器上搭建私有多机器人 AI 团队
- 通过桌面与移动端远程操控编码会话与工具
- 在后台窗口自动执行点击、填表等计算机操作
- 录制屏幕操作生成可运行的技能草稿

## 场景标签

`多智能体` `AI 助手` `语音 Agent` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L17:  A private, always-on AI team on your own server — with real computers, flagship polish, and six true native apps.
> L19: **RokBot** isn't another thin chat wrapper. It's a cleanroom, self-hosted **multi-bot AI operating system** built f
> L85: RokBot cleanly separates its control plane (`@rokbot/host`) from its execution backend (`box`), scaling from a tiny

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 234 --> 450
    line [252, 265, 279, 285, 301, 311, 313, 316, 315, 318, 327, 329, 331, 333, 336, 338, 339, 340, 343, 357, 368, 377, 420, 426, 432, 432]
```

2026-12-04 252 → 2027-01-02 432（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `629171fc1cad` · [字段定义](../../DATASET.md)*
