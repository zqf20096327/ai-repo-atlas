# hongfaqiu/rokbot

⭐ 426 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 组织维护 · 中文 README

**自托管多机器人 AI 工作区：六端原生应用统一管理 AI 机器人**

自托管的多机器人 AI 工作区，将控制面（@rokbot/host）与执行后端（box）分离，支持容器、宿主机、远程节点池与无 Box 四种部署模式。每个机器人可配置人格、Markdown 持久记忆与模型路由（API key + OAuth 2.1 热重载、最多 12 级回退）。功能包括主动语音呼叫、双脑非阻塞对话、屏幕演示教学、后台 CUA 操作、MCP 桥接与编码工作台。提供 Web、macOS/Win/Linux Electron 桌面端、SwiftUI iOS 与 Jetpack Compose Android 客户端，AGPL-3.0-or-later 许可并有商业授权选项。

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

- 模型路由支持 API key 与 OAuth 2.1 混合接入及最多 12 级回退
- 后台 CUA 通过 trycua cua-driver 在不占用鼠标的前提下点击与填表
- 四种部署模式（Container/Host/Remote Pool/No-Box）可按机器人动态切换
- 跨轮前缀复用的 KV 缓存与 Markdown 记忆（profile.md + log/*.md）

## 适用场景

- 在自有服务器上搭建私有多机器人 AI 团队
- 桌面与移动端远程操控编码会话并做 diff 审查
- 录制屏幕演示生成可复用的机器人技能草稿
- 通过 MCP 桥接面板统一配置并共享工具

## 场景标签

`模型网关` `多智能体` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L17:  A private, always-on AI team on your own server — with real computers, flagship polish, and six true native apps.
> L19: **RokBot** isn't another thin chat wrapper. It's a cleanroom, self-hosted **multi-bot AI operating system** built f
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d3b22413ed0c` · [字段定义](../../DATASET.md)*
