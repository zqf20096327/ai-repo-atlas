# monsterbag293-cloud/Antigravity-Android

⭐ 43 · Kotlin · 推送 2026-12-21 · [GitHub](https://github.com/monsterbag293-cloud/Antigravity-Android) · [官网](https://github.com/monsterbag293-cloud/Antigravity-Android/releases) · 个人维护

**在 Android 上原生运行 Google Antigravity agent 工作区的非官方移植**

面向 Android 手机/平板用户的非官方 Google Antigravity 客户端：在设备本地的无特权 Debian 12 PRoot 容器内运行官方未修改的 language_server 二进制及 Python 3.12、Node.js v22、Git，提供项目本地存储、语音输入、Swarm 侧车 UI、定时自动化、MCP 服务器接入与内置 Stable/Nightly 更新器。旧 ARMv8.0 设备可启用内置 QEMU 兼容模式。README 明确警告非官方客户端存在服务条款与账号风险，建议使用副账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PRoot 容器内运行官方 language_server、Python 3.12、Node.js v22 与 Git
- 支持 BYOK API key、远程 HTTP/SSE MCP 服务器与 skills
- Swarm 侧车 UI 与可复用会话的定时自动化
- SHA-256 校验的应用内 Stable/Nightly 双通道更新器

## 适用场景

- 在手机或平板上直接使用 Antigravity agent 工作区
- 移动端管理本地项目存储与语音输入对话
- 通过定时自动化让 agent 任务在后台持续运行

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: An unofficial native Android port and mobile compatibility runtime for **Google Antigravity**, running Antigravity'
> L37: - **On-Device ARM64 PRoot Runtime (`2.40.0` Stable · `2.41.1` Nightly Beta):** Runs the official `language_server`,
> L25: > **Unofficial Client Disclaimer & Account Risk:** This project is an unofficial community port and is not affiliat

## 星数曲线

```mermaid
xychart-beta
    title "monsterbag293-cloud/Antigravity-Android 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 6 --> 46
    line [9, 10, 13, 14, 16, 17, 24, 25, 27, 29, 30, 31, 33, 36, 37, 40, 43]
```

2026-11-23 9 → 2026-12-22 43（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8359b592c820` · [字段定义](../../DATASET.md)*
