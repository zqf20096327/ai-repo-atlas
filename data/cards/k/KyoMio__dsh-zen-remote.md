# KyoMio/dsh-zen-remote

⭐ 47 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护 · 中文 README

**为 DSH 提供手机 PWA 远程操控与多机加密互联的插件**

单个 npm 包形式的 DeepSeek Harness 插件：手机扫码打开独立 PWA 远程操控桌面端 DSH 会话，支持锁屏 Web Push 审批提醒与多机工作区挂载。连接默认走官方托管网关，可用开源 gateway-server 单容器自托管，也支持经 LAN、Tailscale、Caddy 或 Cloudflare Tunnel 的无网关直连；流量用 X25519+AES-256-GCM 端到端加密，无需公网 IP 或端口转发。兼容 DSH 0.2.1 至 0.4.1-alpha.1。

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

- 扫码即开的独立手机 PWA，锁屏 Web Push 推送工具审批与提问通知
- 多机工作区挂载：默认 8 个并发远程主机（可配置至 64）
- 直连优先传输：LAN 直连→UDP 打洞→E2EE 加密中继 1 秒自动回退
- 单一 Docker 容器自托管开源网关，中继层不持解密密钥

## 适用场景

- 在手机上审批 AI agent 的工具调用，不用守在电脑前
- 在办公电脑侧边栏直接挂载家中或服务器上的 DSH 工作区
- 团队 VPS 自托管中继网关，不依赖官方托管服务
- 无公网 IP 的内网机器对外提供远程访问

## 场景标签

 · 领域:开发者工具/AI agent 远程访问

## 证据(README 行号)

> L18: `dsh-zen-remote` is an MIT-licensed, single-package plugin for DeepSeek Harness (DSH) that provides mobile remote c
> L101: `dsh-zen-remote` supports the official hosted gateway, full self-hosting with the open-source gateway, and gateway

## 星数曲线

```mermaid
xychart-beta
    title "KyoMio/dsh-zen-remote 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 30 --> 48
    line [31, 32, 38, 40, 41, 42, 43, 44, 45, 47, 47]
```

2026-12-03 31 → 2027-01-02 47（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `046d2ac1e5af` · [字段定义](../../DATASET.md)*
