# Link2theWorld/Myntra

⭐ 160 · Dart · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Link2theWorld/Myntra) · [官网](https://link2theworld.github.io/Myntra/) · 个人维护 · 中文 README

**防泄露的 NaiveProxy 客户端：阻止 AI agent 暴露真实 IP**

面向 Windows/macOS/Linux/iOS 的代理客户端，以 NaiveProxy（cronet-go Chromium 网络栈）为核心，强制 TUN 严格路由，配合 WFP/pf/nftables 防火墙级 kill switch，在核心崩溃或开机期间持续阻断隧道外流量。IPv6 直接拒绝，DNS 在服务器端解析，UDP 通过同服务器上的 Hysteria2/TUIC 节点承载，无节点时拒绝而非直发。默认阻断局域网并支持白名单，通过粘贴分享链接或订阅导入添加节点。README 明确禁止在中国大陆使用及欺诈用途。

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

- OS 级防火墙 kill switch（WFP/pf/nftables），核心崩溃后阻断仍生效
- 强制 TUN 严格路由，IPv6 阻断，服务器端 DNS 解析，端口 53 隧道外封锁
- UDP/WebRTC 由同服务器 Hysteria2/TUIC 节点承载，无节点则拒绝直发
- 支持 naive+https/naive+quic、Hysteria2、TUIC、VLESS、VMess、Trojan 等链接

## 适用场景

- 在运行 Claude Code、Cursor 等 AI 编码代理的机器上防止真实 IP 泄露
- 阻止不受信脚本或自动化工具绕过系统代理直连网络
- 自建 VPS 节点并通过 Mintyx 部署器一键配对管理

## 场景标签

 · 领域:网络工具/隐私与防泄露

## 证据(README 行号)

> L7: **A leak-proof NaiveProxy client for Windows, macOS, Linux (deb- and rpm-based) and iOS (build it yourself); see Sup
> L29: Myntra is built for machines where you cannot vouch for every process, such as those running AI coding agents,
> L165: Run the agent on a computer where Myntra is connected, under a standard user account. Claude Code, Codex, Cursor o

## 星数曲线

```mermaid
xychart-beta
    title "Link2theWorld/Myntra 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 74 --> 167
    line [81, 125, 160]
```

2026-12-21 81 → 2026-12-23 160（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `eee119deceb0` · [字段定义](../../DATASET.md)*
