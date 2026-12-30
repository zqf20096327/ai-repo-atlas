# Link2theWorld/Myntra

⭐ 346 · Dart · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 组织维护 · 中文 README

**防止 AI 编程代理泄露真实 IP 的开源桌面应用**

面向 Windows 与 macOS 的桌面应用，为运行 AI 编程代理的电脑提供 IP 泄露防护：流量默认经由用户自购服务器（VPS）转出，未走隧道的流量由系统防火墙强制拦截（Windows Filtering Platform/pf/nftables kill switch），TUN 常开、封锁 IPv6、DNS 在服务器端解析、默认阻断局域网与 WSL 逃逸。通过 Mintyx 面板在服务器上部署 VLESS+REALITY、NaiveProxy、Hysteria2 等线路，并提供流量统计、网络日志、指纹检查与服务器桌面化管理。限制：需自备 VPS，UDP 需配套节点，局域网设备默认被阻断需手动加白名单。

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

- 系统级防火墙 kill switch，开机即阻断隧道外流量
- 服务器端 DNS 解析、IPv6 全阻断、局域网默认隔离
- My Fingerprint 检查本机指纹并一键对齐出口时区/语言/地区
- 通过服务器 App Center 安装并管理 Claude Code、Codex 等工具

## 适用场景

- 让 AI 编程代理在电脑上运行命令时不暴露真实 IP
- 自购 VPS 后一键部署代理线路并图形化管理服务器
- 检查本机指纹、根证书与隐私设置是否与出口环境一致

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: Myntra is a free, open-source app for Windows and macOS that helps keep AI coding agents from leaking your real IP a
> L24: You let an AI agent write code and run commands on your computer, and you don't read every line it runs. It may ign
> L123: - **Kill switch at the firewall.** Windows Filtering Platform on Windows, pf on macOS, and nftables on Linux

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/Myntra 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 55 --> 372
    line [81, 125, 160, 277, 308, 319, 329, 333, 346]
```

2026-12-21 81 → 2026-12-30 346（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1a8c8e3a6fe2` · [字段定义](../../DATASET.md)*
