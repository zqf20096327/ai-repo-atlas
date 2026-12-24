# Link2theWorld/Myntra

⭐ 277 · Dart · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 个人维护 · 中文 README

**防泄漏 NaiveProxy 客户端：强制 TUN 与防火墙 kill switch**

基于 Concord core 的 NaiveProxy 客户端，覆盖 Windows、macOS、Linux（deb/rpm）、Android 与 iOS（自构建）。连接时强制 TUN 严格路由，并使用 WFP/pf/nftables 在操作系统层面实现 kill switch，阻断隧道外一切流量，包括绑定物理网卡、IPv6、隧道外 DNS 与 WebRTC/STUN；UDP 由同服务器配对的 Hysteria2/TUIC 节点承载。README 面向运行 AI coding agents 等无法逐进程信任的机器，附带内置 Mintyx 服务器部署与管理、My Fingerprint 指纹检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OS 级防火墙 kill switch（WFP/pf/nftables），核心崩溃或开机时仍保持阻断
- 强制 TUN、阻断 IPv6、服务器侧 DNS，无仅系统代理模式
- NaiveProxy 经 cronet-go 使用 Chromium 网络栈，UDP 由同主机 Hysteria2/TUIC 配对承载
- 内置 Mintyx 服务器部署器与服务器管理面板

## 适用场景

- 在运行 AI coding agent 的电脑上防止真实 IP 泄漏
- 租用海外 VPS 后一键部署并配对自己的代理线路
- 管理多台自建代理服务器的线路、访客与日志

## 场景标签

 · 领域:网络工具/隐私保护

## 证据(README 行号)

> L7: **A leak-proof NaiveProxy client for Windows, macOS, Linux (deb- and rpm-based), Android and iOS (build it yourself)
> L32: Myntra is built for machines where you cannot vouch for every process, such as those running AI coding agents,
> L90: - **Kill switch at the firewall.** Windows Filtering Platform on Windows, pf on macOS, and nftables on Linux

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/Myntra 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 62 --> 296
    line [81, 125, 160, 277]
```

2026-12-21 81 → 2026-12-24 277（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6a9ec547a4dc` · [字段定义](../../DATASET.md)*
