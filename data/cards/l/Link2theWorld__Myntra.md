# Link2theWorld/Myntra

⭐ 333 · Dart · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 组织维护 · 中文 README

**防止 AI 编码代理泄露真实 IP 的桌面防护应用**

面向 Windows 与 macOS 的免费开源应用，用于防止 AI 编码代理在运行命令时绕过代理设置而暴露真实 IP。连接后默认流量走自建服务器，其余流量由系统防火墙拦截（Windows WFP、macOS pf、Linux nftables），阻断 IPv6 与隧道外 DNS，UDP 经同服务器上的 Hysteria2/TUIC 节点承载。提供一键部署（Mintyx 面板）、指纹设置、流量统计、请求审计，并可在服务器上安装 Claude Code/Codex 等工具。限制：需自备 VPS；保护范围是运行 Myntra 的机器而非服务器本身。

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

- 防火墙级 kill switch，从开机到接管期间保持拦截
- IPv6 阻断与服务器端 DNS 解析，UDP 经 Hysteria2/TUIC 承载
- 一键部署自建服务器并像桌面一样管理（终端/Docker/文件窗口）
- My Fingerprint：时区/语言/区域一键对齐出口

## 适用场景

- 使用 Claude Code/Codex 等代理时防止真实 IP 泄露
- 管理自建代理服务器并查看流量与请求来源
- 将系统指纹调整为出口国家配置

## 场景标签

 · 领域:隐私/网络安全工具

## 证据(README 行号)

> L1: Myntra icon: IP leak protection for AI coding agents
> L7: Myntra is a free, open-source app for Windows and macOS that helps keep AI coding agents from leaking your real IP a
> L24: You let an AI agent write code and run commands on your computer, and you don't read every line it runs. It may ign

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/Myntra 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 56 --> 358
    line [81, 125, 160, 277, 308, 319, 329, 333]
```

2026-12-21 81 → 2026-12-28 333（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `90626c677667` · [字段定义](../../DATASET.md)*
