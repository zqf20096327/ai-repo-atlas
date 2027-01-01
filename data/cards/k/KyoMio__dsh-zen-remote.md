# KyoMio/dsh-zen-remote

⭐ 47 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护 · 中文 README

**DSH 用户的手机 PWA 远程操控与多机加密互联插件**

面向 DeepSeek Harness (DSH) 的单包插件：手机扫码在 Safari/Chrome 打开独立 PWA，提供锁屏 Web Push（工具审批与提问通知）与会话管理；另一台 DSH 电脑可将远端 workspace 挂载到原生气泡侧边栏，支持远端终端、文件树、Git 面板与第三方插件桥接。连接默认走官方托管网关，可单容器自托管开源 gateway-server，也支持经 LAN/Tailscale/Caddy/Cloudflare Tunnel 的无网关直连，流量经 X25519+AES-256-GCM 端到端加密。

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

- 扫码即开的独立 PWA，免 App Store/APK，支持锁屏 Web Push
- 远端 workspace 挂载至 DSH 原生侧边栏，默认并行 8 主机（可配至 64）
- 直连优先传输：LAN→UDP 打洞→E2EE 中继 1 秒自动回退
- 官方网关、自托管 gateway-server、无网关直连三种部署方式

## 适用场景

- 离开电脑时用手机审批 Agent 工具调用与回答提问
- 把办公室电脑和 Linux 服务器的 workspace 挂到家用电脑侧边栏
- 在自托管 VPS 上自建中继网关管理多台设备

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: `dsh-zen-remote` is an MIT-licensed, single-package plugin for DeepSeek Harness (DSH) that provides mobile remote c
> L101: `dsh-zen-remote` supports the official hosted gateway, full self-hosting with the open-source gateway, and gateway

## 星数曲线

```mermaid
xychart-beta
    title "KyoMio/dsh-zen-remote 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30 --> 48
    line [31, 32, 38, 40, 41, 42, 43, 44, 45, 47, 47]
```

2026-12-02 31 → 2027-01-01 47（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3da19525dcf7` · [字段定义](../../DATASET.md)*
