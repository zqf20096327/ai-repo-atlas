# KyoMio/dsh-zen-remote

⭐ 45 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护 · 中文 README

**给 DSH 用户加密组网多机会话共享与手机远程操控**

DeepSeek Harness 插件，提供三种角色：peer 节点跨 LAN/NAT 组成端到端加密双向虚拟 mesh、host 独立共享会话、client 挂载最多 8 台主机。无需公网 IP，通过官方网关或自托管网关获得扫码打开的手机 PWA 与锁屏 Web Push。支持 OAuth 一键登录、中继边缘延迟探测、zr-net:// 邀请链加入。通过 DSH 插件界面或 npx 安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种角色（peer/host/client）的会话共享架构
- X25519 + AES-256-GCM 端到端加密，网关不持有会话密钥
- 零公网 IP：UDP 打洞 + 加密中继，网关服务扫码 PWA 与锁屏推送
- 自托管网关支持通配证书、容器热更新与五状态设备准入

## 适用场景

- 多台电脑间互通挂载彼此的 DSH 会话
- 用手机扫码远程操控家里的 DSH 主机并接收锁屏推送
- 团队自托管网关统一管理设备接入

## 场景标签

 · 领域:网络/远程访问工具

## 证据(README 行号)

> L3:  One DeepSeek Harness plugin, three roles — built for cross-machine peer mesh.
> L20: **What is dsh-zen-remote?** An open-source plugin for DeepSeek Harness that links your computers into an end-to-end

## 星数曲线

```mermaid
xychart-beta
    title "KyoMio/dsh-zen-remote 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 28 --> 46
    line [29, 30, 31, 32, 38, 40, 41, 42, 43, 44, 45]
```

2026-11-20 29 → 2026-12-19 45（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c537ec1a1a80` · [字段定义](../../DATASET.md)*
