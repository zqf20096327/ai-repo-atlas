# Link2theWorld/Myntra

⭐ 125 · Dart · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 个人维护 · 中文 README

**为运行 AI agent 的机器提供防泄漏 NaiveProxy 桌面客户端**

Windows/macOS 桌面 NaiveProxy 客户端，面向无法担保每个进程行为的机器（如运行 AI 编码 agent、脚本的设备）。机制：强制 TUN 严格路由 + 操作系统防火墙 kill switch（Windows WFP / macOS pf），核心崩溃或开机时阻断仍生效；IPv6 阻断、DNS 在服务端解析、UDP 经同服务器 Hysteria2/TUIC 节点承载否则拒绝。支持粘贴分享链接与订阅导入，服务器可由同作者的 Mintyx 部署器一键部署并配对。明确禁止在中国大陆使用及用于欺诈滥用。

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

- OS 级防火墙 kill switch，核心崩溃后阻断仍持续
- IPv6 阻断、服务端 DNS、隧道外 53 端口封锁
- UDP/WebRTC 由同服务器 Hysteria2/TUIC 节点承载，否则硬拒
- 支持 WSL 2 覆盖与 LAN 默认隔离加白名单

## 适用场景

- 在运行 AI 编码 agent 的电脑上防止真实 IP 泄漏
- 通过 Mintyx 在境外 VPS 一键部署并配对代理服务器
- 阻止应用绑定物理网卡或向 ISP DNS 发起查询

## 场景标签

 · 领域:网络工具/代理客户端

## 证据(README 行号)

> L7: **A leak-proof NaiveProxy desktop client for Windows and macOS.** While connected, forced TUN strict routing and an 
> L29: Myntra is built for machines where you cannot vouch for every process, such as those running AI coding agents,

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/Myntra 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 77 --> 129
    line [81, 125]
```

2026-12-21 81 → 2026-12-22 125（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c42f71a4f5b2` · [字段定义](../../DATASET.md)*
