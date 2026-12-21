# KyoMio/dsh-zen-remote

⭐ 45 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护 · 中文 README

**DSH 插件：手机 PWA 远程操控与多机加密组网**

DeepSeek Harness（DSH）的开源插件，提供三种角色：Peer 多机双向加密组网、Host 单机被手机/桌面端访问、Desktop Client 挂载最多 8 个主机的会话。手机扫码即开 PWA（iOS Safari/Android Chrome），免安装应用、免公网 IP，并支持锁屏 Web Push 推送。采用 X25519 + AES-256-GCM 端到端加密，可用官方托管网关（zen-remote.com）或自托管 gateway-server（Docker 部署）。通过 DSH 插件市场或 npx 安装，MIT 许可。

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

- 三种角色：peer 双向组网 / host 单机共享 / client 挂载 8 主机
- 扫码即开 PWA + 锁屏 Web Push，免公网 IP
- X25519 + AES-256-GCM 端到端加密，网关不持有会话密钥
- Plugin Bridge 跨机同步插件面板（如 dsh-better-sidebar）

## 适用场景

- 在外用手机远程操控家里/办公室的 DSH 会话
- 多台电脑组建加密 mesh，互挂会话与工作区
- 团队自托管网关统一管理成员设备接入

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: **What is dsh-zen-remote?** `dsh-zen-remote` is an open-source DeepSeek Harness (DSH) plugin for mobile remote cont
> L3:  One DeepSeek Harness plugin, three roles — mobile remote control &amp; multi-machine end-to-end encrypted mesh.

## 星数曲线

```mermaid
xychart-beta
    title "KyoMio/dsh-zen-remote 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 29 --> 46
    line [30, 31, 32, 38, 40, 41, 42, 43, 44, 45, 45]
```

2026-11-22 30 → 2026-12-21 45（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ed557c55b05c` · [字段定义](../../DATASET.md)*
