# CryAdmin/CryGUARD

⭐ 3 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/CryAdmin/CryGUARD) · 个人维护

**Windows 防火墙 kill switch：VPN 断开时阻止 AI 客户端联网**

面向 Windows 10/11 的免费开源工具，通过 Windows Filtering Platform（WFP）自有子层的持久化防火墙规则，在 VPN 未连接时阻止 Claude、ChatGPT/Codex、GitHub Copilot 的地址与本地程序（含 Claude 桌面应用、Claude Code、VS Code 扩展）联网，防止从不受支持地区直连登录；其余流量不受影响。默认「仅 AI」模式，另有 `all` 全局模式；后台 SYSTEM 服务每 5 秒校验规则，DNS 解析由服务直接向 1.1.1.1/8.8.8.8 查询。限制：系统代理模式下终端类工具需 TUN 才能经 VPN 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 WFP 高权重子层的持久化拦截规则，重启/睡眠后仍生效
- 默认仅拦截 AI 服务地址，其余互联网流量正常
- 支持两种模式：claude（仅 AI）与 all（全部经 VPN）
- 与任意 TUN 模式 VPN 客户端配合（Hiddify、v2rayN、Clash、sing-box 等）

## 适用场景

- 在服务受限地区通过 VPN 使用 Claude/ChatGPT，防止 VPN 断开时真实 IP 泄露
- 保护终端中的 Claude Code 与 VS Code 扩展不绕过 VPN 联网
- 笔记本睡眠唤醒或 VPN 掉线期间阻止 AI 客户端直连

## 场景标签

 · 领域:网络工具/隐私安全

## 证据(README 行号)

> L47: **CryVPN Guard AI** is a free open-source AI kill switch for Windows: it helps keep your Claude / ChatGPT account f
> L50: their addresses (and the Claude apps) are blocked by Windows Filtering Platform filters; the rest of the
> L93: Правила ставятся в сетевой экран самой Windows — **WFP** (Windows Filtering Platform), в свой подслой

## 星数曲线

```mermaid
xychart-beta
    title "CryAdmin/CryGUARD 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b98e0f1ab4d8` · [字段定义](../../DATASET.md)*
