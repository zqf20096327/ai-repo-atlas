# Solar-Beam-Studio/showscreen

⭐ 3 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Solar-Beam-Studio/showscreen) · [官网](https://showscreen.org) · 组织维护

**P2P 远程协助与屏幕共享工具，支持 AI 调试接入**

用 Rust 编写的开源跨平台 P2P 远程支持工具，面向两人协助场景：求助方下载单文件即可生成 5 分钟有效的 6 位一次性电话码，协助方点对点连接，NAT 受限时经端到端加密中继回退，全程无需账号。内置密码字段遮挡、默认仅查看、双 Esc 紧急停止等安全机制。协助方机器可通过 MCP 或 CLI 接入本地 AI agent，提供截图、UI 树读取、光标/键盘控制等工具，并支持 Copilot/Supervised/Auto 三档 AI 权限策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 位一次性电话码 + 直接 P2P QUIC 连接（iroh），中继加密回退
- MCP + CLI 原生 AI 调试桥，支持截图、UI 树、光标、键盘控制等 13 类工具
- 密码字段自动遮挡与 AI 输入拦截、双 Esc kill switch、双屏可见操作日志
- MIT 许可，提供 Windows/macOS/Linux 预编译安装

## 适用场景

- 帮家人朋友远程排查电脑问题，无需对方装任何软件
- 协助方让本地 AI agent 查看远端屏幕并辅助调试
- 企业内网环境用 --lan-only 做纯局域网协助

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Open-source, cross-platform peer-to-peer remote support built in Rust (a lightweight MIT alternative to TeamViewer 
> L51: - **The person giving help (and their AI)**: types the 6-digit code (or pastes an offline `SHOW-...` ticket), conne
> L66: - **Native AI debugging bridge (`showscreen mcp` and `showscreen ai`)**:

## 星数曲线

```mermaid
xychart-beta
    title "Solar-Beam-Studio/showscreen 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a74b88c9dd28` · [字段定义](../../DATASET.md)*
