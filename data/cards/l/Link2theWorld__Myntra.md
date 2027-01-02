# Link2theWorld/Myntra

⭐ 453 · Dart · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 个人维护 · 中文 README

**防止 AI 编码代理泄露真实 IP 的开源防护应用**

面向 Windows/macOS/Linux/Android/iOS 的桌面与移动应用，为运行 AI 编码代理的设备提供 IP 泄露防护：流量默认经由用户自租的服务器转发，未走隧道的数据由系统防火墙阻断（kill switch 与严格模式）。提供一键部署服务器端（VLESS+REALITY、可选 NaiveProxy 与 Hysteria2 线路）、DNS 与 IPv6 处理、指纹查看与系统时区/语言伪装、代理会话计数与网络日志。禁止用于中国大陆使用、账号池、模型蒸馏及欺诈滥用。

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

- 系统级 kill switch 与严格模式：未走隧道的流量被防火墙阻断
- 一键部署自有服务器，生成 VLESS+REALITY 线路，可选 NaiveProxy/Hysteria2
- 服务端 DNS 解析、封禁隧道外 53 端口明文 DNS、默认关闭 IPv6
- 指纹查看：时区/语言伪装、根证书管理、风险软件列表

## 适用场景

- 运行 Claude Code 等 AI 编码代理时避免真实 IP 暴露
- 管理自租 VPS 并为家人设备添加访客线路
- 检查本机指纹、根证书与被风控关注的软件列表

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Myntra is a free, open-source app for Windows and macOS that helps keep AI coding agents from leaking your real IP a
> L28: So Myntra doesn't count on programs to behave. While it's connected, whatever doesn't go through the tunnel is bloc
> L185:  Leak protection : the system firewall blocks what doesn't go through your server

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/Myntra 星数(近 12 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 44 --> 490
    line [81, 125, 160, 277, 308, 319, 329, 333, 346, 443, 453, 453]
```

2026-12-21 81 → 2027-01-02 453（+372）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c9436a74d9ce` · [字段定义](../../DATASET.md)*
