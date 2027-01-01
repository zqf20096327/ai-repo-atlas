# Link2theWorld/Myntra

⭐ 453 · Dart · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 组织维护 · 中文 README

**防止 AI 编程代理泄露真实 IP 的 Windows/macOS 应用**

面向在本地运行 AI 编程代理的用户：代理可能绕过代理设置直连网络、查询 ISP DNS 或经 UDP 发送请求，从而暴露真实 IP。Myntra 的做法是不依赖程序自觉——连接期间系统防火墙（Windows Filtering Platform/pf/nftables）阻断所有未进入 TUN 隧道的流量，DNS 解析移到服务器端，IPv6 与默认局域网被封锁，UDP 经 Hysteria2/TUIC 节点承载。服务器由用户自租 VPS，应用内一键部署 VLESS+REALITY、NaiveProxy、Hysteria2 线路。提供指纹检查、流量统计与网络日志，另附禁用条款与 Android 风险提示。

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

- 防火墙级 kill switch：未走隧道的流量（含转发容器/VM 流量）全部阻断
- 服务器端 DNS 解析、IPv6 封锁、UDP 经 Hysteria2/TUIC 承载
- My Fingerprint：检查系统时间区/语言/根证书等与出口匹配度并一键对齐
- 流量统计与网络日志本地保存，可随时清除

## 适用场景

- 在本机运行 Claude Code/Codex 等 AI 编程代理时防止真实 IP 暴露
- 给家庭成员设备添加访问者，共享自己的服务器出口
- 核查本机指纹（时区/语言/根证书）是否与出口国家一致

## 场景标签

 · 领域:网络隐私/安全工具

## 证据(README 行号)

> L7: Myntra is a free, open-source app for Windows and macOS that helps keep AI coding agents from leaking your real IP a
> L28: So Myntra doesn't count on programs to behave. While it's connected, whatever doesn't go through the tunnel is bloc
> L173: On Windows and macOS, the home page shows how many conversations Claude, Codex and Antigravity are running at once

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/Myntra 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 44 --> 490
    line [81, 125, 160, 277, 308, 319, 329, 333, 346, 443, 453]
```

2026-12-21 81 → 2027-01-01 453（+372）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `59dd92a8e83b` · [字段定义](../../DATASET.md)*
