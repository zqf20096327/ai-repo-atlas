# GHSaiMo/antigravity-mobile

⭐ 320 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/GHSaiMo/antigravity-mobile) · [官网](https://multigravity.app) · 组织维护

**Google Antigravity 的移动/手表端伴侣客户端，远程审阅与批准 agent 任务**

Multigravity 是 Google Antigravity 的独立开源伴侣客户端，覆盖 iOS、Apple Watch、Android 与 Web/PWA。用户在离开桌面后可在手机上查看 agent 会话与代码 diff、通过锁屏 Live Activity、Dynamic Island 或手表批准高风险命令、查看 5 小时/每周配额小组件。通过本地运行的 Go 网关 mgy 连接主机，支持 LAN/Tailscale/IPv6/自建中继，中继会话端到端加密；手机端配对无需 Google 密码。分发包含 App Store、Google Play、直接 APK、TestFlight。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 锁屏 Live Activity、Dynamic Island、Apple Watch 交互式 Allow/Deny 批准
- 本地 Go 网关 mgy，LAN/Tailscale/IPv6/自建中继连接，E2EE 加密
- 5h/7d 配额小组件与多账号切换，20 周 token 热力图
- PTY 终端、Git Commit/Push、并行子 agent 状态卡与 Mermaid 计划审阅

## 适用场景

- 离开电脑时在手机上审阅并批准 agent 的命令与计划
- 通过手表或锁屏快捷批准高风险命令
- 随时查看 agent 配额消耗与 token 支出
- 在外网通过自建中继安全连接家里主机

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Keep working with Antigravity when you step away from your desk.**
> L9: Multigravity is an independent, MIT-licensed companion for Google Antigravity. Review changes on your phone, approve
> L21: **2.** Choose one installer. Run `mgy` in the foreground and leave it running. If the service is already running, s

## 星数曲线

```mermaid
xychart-beta
    title "GHSaiMo/antigravity-mobile 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 20 --> 347
    line [47, 53, 55, 59, 73, 85, 96, 107, 119, 154, 182, 197, 204, 213, 224, 232, 243, 256, 261, 269, 275, 283, 298, 304, 310, 316, 320]
```

2026-11-28 47 → 2026-12-27 320（+273）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1ac3942d0314` · [字段定义](../../DATASET.md)*
