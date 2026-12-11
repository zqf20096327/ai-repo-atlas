# pocketclaw/pocketclaw

⭐ 31 · Shell · MIT · 推送 2026-11-10 · [GitHub](https://github.com/pocketclaw/pocketclaw) · [官网](https://pocketclaw.dev) · 个人维护

**在 2015 年 1GB 内存旧安卓手机上自托管 AI agent 网关**

一项已归档的实验工程：在 Moto E2（1GB RAM、Android 6、ARM32）上运行 OpenClaw 网关，通过 Telegram 机器人提供 24/7 自托管 AI 助手，并配套看门狗自重启、Termux:Boot 开机自启、V8 堆限制与 37 个包前缀懒加载等 1GB 内存调优手段。提供 `pocketclaw` CLI 与 4 页 Web 仪表盘及原生启动器 APK。支持任意 OpenAI 兼容 provider，语音消息经 OpenAI Whisper 转写。项目维护状态为 best-effort，不保证修复，且所用 OpenClaw 版本存在已公开的安全通告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在 1GB RAM 旧手机上运行 OpenClaw 网关并实现崩溃/重启后自恢复
- 37 个懒加载包前缀、V8 堆上限、定期 GC 等内存调优
- 57 项文档化的绕行方案记录于 HACKS.md
- 含原生启动器 APK 与同网段访问的 4 页仪表盘

## 适用场景

- 把抽屉里的旧安卓手机变成 24/7 Telegram AI 助手
- 研究在低内存 ARM32 设备上运行 Node.js 网关的调优手段
- 参考针对旧 Android 版本的兼容 shim 与精简方案

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L72: - **A Telegram bot** running on the phone, powered by the OpenClaw gateway
> L73: - **Any OpenAI-compatible AI provider** configured in `openclaw.json` (see Pick your AI)
> L179: - **Pin OpenClaw.** Install `openclaw@2026.2.12`, the last version this project ran. An unpinned `npm install -g o

## 星数曲线

```mermaid
xychart-beta
    title "pocketclaw/pocketclaw 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-12-11"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-12 30 → 2026-12-11 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d7adefc0bb7c` · [字段定义](../../DATASET.md)*
