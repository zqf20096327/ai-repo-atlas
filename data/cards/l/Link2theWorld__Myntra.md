# Link2theWorld/Myntra

⭐ 277 · Dart · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 个人维护 · 中文 README

**防泄漏的 NaiveProxy 客户端：强制 TUN + 防火墙 kill switch 阻止真实 IP 暴露**

面向 Windows/macOS/Linux/iOS 的 NaiveProxy 客户端，核心机制是连接期间强制 TUN 严格路由并施加操作系统级防火墙 kill switch（Windows 用 WFP、macOS 用 pf、Linux 用 nftables），阻断一切不经隧道的流量；IPv6 被封禁、DNS 在服务端解析、UDP 由同服务器上配对的 Hysteria2/TUIC 节点承载。定位场景是运行 AI 编码 agent、脚本等不可控进程的机器，防止任一进程泄露真实 IP。通过 cronet-go 使用 Chromium 网络栈，可粘贴分享链接或订阅导入服务器，配套同作者的 Mintyx 面板部署与配对服务器。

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

- OS 级 kill switch（WFP/pf/nftables），核心崩溃或开机时阻断仍生效
- 强制 TUN 严格路由，无仅系统代理模式；IPv6 路径被封禁
- UDP/WebRTC 由同主机 Hysteria2/TUIC 节点承载，否则直接拒绝
- 支持 WSL 2 覆盖与 LAN 默认隔离加白名单

## 适用场景

- 在运行 AI 编码 agent 的机器上防止进程泄露真实 IP
- 自建 VPS 并通过 Mintyx 部署器一键配对服务器
- 需要防 DNS/IPv6/WebRTC 泄漏的代理使用场景
- 海外环境下访问网络同时隐藏本机身份

## 场景标签

 · 领域:网络工具/隐私安全

## 证据(README 行号)

> L7: **A leak-proof NaiveProxy client for Windows, macOS, Linux (deb- and rpm-based) and iOS (build it yourself); see Sup
> L29: Myntra is built for machines where you cannot vouch for every process, such as those running AI coding agents,
> L87: - **Kill switch at the firewall.** Windows Filtering Platform on Windows, pf on macOS, and nftables on Linux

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3e08c0514f47` · [字段定义](../../DATASET.md)*
