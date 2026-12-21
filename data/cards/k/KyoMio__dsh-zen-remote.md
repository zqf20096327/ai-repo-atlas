# KyoMio/dsh-zen-remote

⭐ 45 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护 · 中文 README

**DSH 插件：零公网 IP 组网远程操控多台 DSH 电脑**

DeepSeek Harness 插件，提供三种角色：Peer 节点跨 LAN/NAT 组成端到端加密 P2P 网格、Host 独立共享会话、Desktop Client 挂载最多 8 台主机。通过中继网关（官方 zen-remote.com 或自托管 gateway-server）向手机 PWA 提供扫码访问与锁屏 Web Push，加密采用 X25519 + AES-256-GCM，网关不持有会话密钥。支持 OAuth 登录、多边缘延迟探测、zr-net:// 邀请链接与手动审批。通过 DSH 插件市场或 npx 安装。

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

- 三种角色架构：peer 双向网格 / host 1→N 共享 / client 连接最多 8 台主机
- X25519 + AES-256-GCM 端到端加密，中继边缘不持有会话密钥
- 网关托管的手机 PWA（扫码打开）与锁屏 Web Push 通知
- 自托管网关支持 docker 部署、通配证书 PWA 隧道与五态成员准入

## 适用场景

- 无公网 IP 的多台电脑之间互相挂载 DSH 会话
- 手机扫码远程操控家中或机房里的 DSH 主机
- 团队自托管中继网关统一管理成员设备

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  One DeepSeek Harness plugin, three roles — built for cross-machine peer mesh.
> L20: **What is dsh-zen-remote?** An open-source plugin for DeepSeek Harness that links your computers into an end-to-end
> L26: |**Peer Node (`peer`)**|Multiple computers forming a two-way mesh across LANs / NATs, or gateway-served mobile cont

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `be075530f0b4` · [字段定义](../../DATASET.md)*
