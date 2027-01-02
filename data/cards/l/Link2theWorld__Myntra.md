# Link2theWorld/Myntra

⭐ 462 · Dart · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 组织维护 · 中文 README

**防止 AI 编码代理泄露真实 IP 的开源桌面应用**

一款面向 Windows 与 macOS 的免费开源应用，为运行 AI 编码代理的电脑提供 IP 泄露防护。核心机制是不依赖程序自觉：连接后系统防火墙阻止一切不经自建服务器隧道的流量，包括 kill switch（开机即生效、核心崩溃仍保留）、strict mode（仅管理员可放行直连）、服务器端 DNS 解析、IPv6 关闭与 UDP/ WebRTC 强制走同一出口。附带指纹查看（时区/输入法/根证书/62 类风控可见软件）、Claude/Codex 并发计数与流量网络日志。需要用户自备 VPS，内置部署流程，禁止大陆使用等场景。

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

- 系统防火墙级 kill switch：开机即阻断，核心崩溃仍保留
- strict mode：未连接时全阻断，仅管理员可放行直连
- 服务器端 DNS 解析、明文 53 端口与 IPv6 阻断
- 指纹面板：查看时区/输入法/根证书与 62 类风控可见软件

## 适用场景

- 运行 Claude Code 等 AI 编码代理时防止真实 IP 暴露
- 为全家设备统一提供经自建服务器的出口
- 检查本机可能被风控读取的软件与指纹信息

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: Myntra is a free, open-source app for Windows and macOS that helps keep AI coding agents from leaking your real IP a
> L185:  Leak protection : the system firewall blocks what doesn't go through your server
> L207:  Conversations at work : how many Claude, Codex and Antigravity are running at once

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d3c0088f1e39` · [字段定义](../../DATASET.md)*
