# KyoMio/dsh-zen-remote

⭐ 45 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护 · 中文 README

**DeepSeek Harness 的手机 PWA 远程操控与多机加密互联插件**

面向 DeepSeek Harness (DSH) 的单包插件：手机扫码在 Safari/Chrome 打开独立 PWA，提供锁屏 Web Push 审批与提问通知、会话列表、文件上传等移动端界面；支持在另一台 DSH 桌面端侧边栏挂载远程工作区（默认最多 8 主机，可配 64），并保留远程终端、文件树、Git 面板等完整功能。连接优先直连（LAN/UDP 打洞），失败 1 秒内回退到端到端加密中继（X25519+AES-256-GCM），无需公网 IP；支持官方网关、开源 gateway-server 自托管或 Tailscale/Cloudflare Tunnel 直连。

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

- 锁屏 Web Push：工具审批超 5 秒未通过即推送，ask_user_question 即时推送
- 端到端加密中继，网关不持有会话解密密钥，本地 TOFU 身份钉扎
- 多机工作区挂载与会话级共享边界，48 小时空闲自动关闭远程访问
- 官方托管网关、单容器自托管网关、免网关直连三种部署方式

## 适用场景

- 外出时用手机批准或答复电脑上运行的 DSH agent 会话
- 办公室电脑与 Linux 服务器工作区在 DSH 侧边栏互挂管理
- 内网/无公网环境下远程访问家中的 DSH 机器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: `dsh-zen-remote` is an MIT-licensed, single-package plugin for DeepSeek Harness (DSH) that provides mobile remote c
> L92: - **Full official DSH surface.** Supports streaming chat, queues, subagents, `/side` sidechat, workspace file trees

## 星数曲线

```mermaid
xychart-beta
    title "KyoMio/dsh-zen-remote 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-28"]
    y-axis "stars" 30 --> 46
    line [31, 32, 38, 40, 41, 42, 43, 44, 45, 45]
```

2026-11-29 31 → 2026-12-28 45（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cfd64a1dc739` · [字段定义](../../DATASET.md)*
