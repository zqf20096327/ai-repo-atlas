# KyoMio/dsh-zen-remote

⭐ 45 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护

**DSH 插件：零公网 IP 手机远程操控与多机加密组网**

DeepSeek Harness（DSH）的开源插件，提供三种角色：手机扫码打开 PWA 远程控制桌面会话并推送锁屏 Web Push、多台电脑组建成端到端加密 P2P 虚拟 mesh（X25519+AES-GCM，UDP 打洞+加密中继）、桌面客户端挂载最多 8 台主机的会话。Plugin Bridge 跨机同步 dsh-better-sidebar 等插件面板。可用 DSH 插件页 UI 安装或 npx CLI 安装；中继网关可选官方托管（zen-remote.com，OAuth 登录）或仓库内自部署 Docker 镜像，host/client 模式可无网关独立配对。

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

- 扫码即开的 iOS/Android PWA 远程控制，无需装 App 与公网 IP
- peer/host/client 三角色：双向 mesh、1→N 分享、N→1 挂载（≤8 主机）
- E2EE X25519+AES-GCM，网关与中继节点不持有会话密钥
- 官方托管网关（OAuth+多边缘择优）或自部署 gateway-server Docker 可选

## 适用场景

- 用手机远程查看和操控家里的 DSH 桌面会话
- 把多台电脑的会话挂载到一个侧边栏统一管理
- 团队自建中继网关，成员经 zr-net:// 邀请链接入网

## 场景标签

 · 领域:开发工具/远程访问与组网

## 证据(README 行号)

> L3:  One DeepSeek Harness plugin, three roles — mobile remote control &amp; multi-machine end-to-end encrypted mesh.
> L20: **What is dsh-zen-remote?** `dsh-zen-remote` is an open-source DeepSeek Harness (DSH) plugin for mobile remote cont

## 星数曲线

```mermaid
xychart-beta
    title "KyoMio/dsh-zen-remote 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 29 --> 46
    line [30, 31, 32, 38, 40, 41, 42, 43, 44, 45, 45]
```

2026-11-25 30 → 2026-12-24 45（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `51ec5fc479fa` · [字段定义](../../DATASET.md)*
