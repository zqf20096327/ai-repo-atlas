# KyoMio/dsh-zen-remote

⭐ 45 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护 · 中文 README

**为 DSH 用户提供手机 PWA 远程操控与多机加密组网**

DeepSeek Harness (DSH) 的开源插件，提供三类角色：手机扫码打开 PWA 远程操控桌面会话并接收锁屏 Web Push；多台电脑组成端到端加密的 P2P mesh，在一个桌面侧边栏挂载远端工作区；以及 host/client 单机配对共享会话。加密采用 X25519 + AES-256-GCM，无需公网 IP，通过 UDP 打洞加加密中继回退。可自托管开源 relay 网关或使用官方托管网关（OAuth 登录、多边缘延迟探测）。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫码即开 PWA，无需安装 App 与公网 IP，支持锁屏 Web Push
- 端到端加密 P2P mesh（X25519 + AES-256-GCM），跨 LAN/NAT 组网
- Plugin Bridge 跨机同步 dsh-better-sidebar 等插件面板
- 支持自托管网关（Docker 部署）与官方托管网关两种方式

## 适用场景

- 在外用手机操控家里电脑上的 DSH 会话
- 多台电脑之间互相挂载共享彼此的会话
- 团队自建 relay 网关统一管理设备接入

## 场景标签

 · 领域:AI 工具基础设施/远程接入

## 证据(README 行号)

> L3:  One DeepSeek Harness plugin, three roles — mobile remote control &amp; multi-machine end-to-end encrypted mesh.
> L20: **What is dsh-zen-remote?** `dsh-zen-remote` is an open-source DeepSeek Harness (DSH) plugin for mobile remote cont

## 星数曲线

```mermaid
xychart-beta
    title "KyoMio/dsh-zen-remote 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 29 --> 46
    line [30, 31, 32, 38, 40, 41, 42, 43, 44, 45, 45]
```

2026-11-24 30 → 2026-12-23 45（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `acdf5281e61b` · [字段定义](../../DATASET.md)*
