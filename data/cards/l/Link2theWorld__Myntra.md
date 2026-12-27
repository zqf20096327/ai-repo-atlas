# Link2theWorld/Myntra

⭐ 329 · Dart · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 个人维护 · 中文 README

**给 AI 编码代理防 IP 泄露的 Windows/macOS 桌面应用**

免费开源的 Windows/macOS 应用，让 AI 编码代理的流量经用户自有服务器中转，并借助操作系统防火墙（WPF/pf/nftables）阻断一切不经隧道的连接，以防真实 IP 泄露。提供 TUN 常开、IPv6 封锁、服务端 DNS 解析、UDP 经 Hysteria2 等节点转发、局域网默认封锁等机制；另有指纹管理、Claude Code/Codex 在服务器端安装运行、服务器桌面化管理等功能。需自行租用 VPS 并部署 Mintyx 服务端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 防火墙层 kill switch（WPF/pf/nftables），开机即生效
- IPv6 封锁 + DNS 服务端解析 + UDP 经 Hysteria2 转发
- 支持 NaiveProxy/VLESS+REALITY 协议与 China direct 路由
- 可在服务器 App Center 安装并管理 Claude Code、Codex

## 适用场景

- 运行 AI 编码代理时防止真实 IP 通过 DNS/UDP 绕过代理泄露
- 用自有 VPS 统一管理家庭多设备的代理线路
- 在服务器上以图形界面管理 Claude Code/Codex 会话与环境

## 场景标签

 · 领域:网络安全/隐私工具

## 证据(README 行号)

> L7: Myntra is a free, open-source app for Windows and macOS that helps keep AI coding agents from leaking your real IP a
> L123: - **Kill switch at the firewall.** Windows Filtering Platform on Windows, pf on macOS, and nftables on Linux
> L172: - **Claude Code, Codex and Hermes Agent on your server.** Install them from the server's App Center. Claude Code a

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/Myntra 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 57 --> 353
    line [81, 125, 160, 277, 308, 319, 329]
```

2026-12-21 81 → 2026-12-27 329（+248）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e91731498c46` · [字段定义](../../DATASET.md)*
