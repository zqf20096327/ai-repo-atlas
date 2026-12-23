# monsterbag293-cloud/Antigravity-Android

⭐ 43 · Kotlin · 推送 2026-12-22 · [GitHub](https://github.com/monsterbag293-cloud/Antigravity-Android) · [官网](https://github.com/monsterbag293-cloud/Antigravity-Android/releases) · 个人维护

**在 Android 本地运行 Google Antigravity agent 工作区的非官方移植**

Google Antigravity 的非官方 Android 原生移植与移动兼容运行时，用 Kotlin 与 Jetpack Compose 构建。通过内含 Debian 12 的 PRoot 容器在设备本地运行上游未修改的 language_server 二进制及 Python 3.12、Node.js v22、Git，无需云 VM 或 tether PC。支持 Swarm 自动化、语音听写、MCP 服务器接入、BYOK API key。提供 Stable 与 Nightly 双通道 APK，与官方应用并存。README 明示非官方客户端存在服务条款与账号风险。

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

- 本地 ARM64 PRoot 运行时运行官方 language_server 与 Python/Node.js/Git
- Swarm 侧车界面与持久化定时自动化
- 远程 HTTP/SSE MCP 服务器、skills 与 Chrome Custom Tab OAuth
- 应用内 Stable/Nightly 更新器（SHA-256 校验下载）

## 适用场景

- 在手机/平板上本地运行 Antigravity agent 工作区
- 无云 VM 或联网电脑时使用 coding agent
- 在移动端管理项目文件并接收 agent 通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > **This unofficial port runs the full Antigravity workspace locally on-device** using a self-contained PRoot Linux
> L15: An unofficial native Android port and mobile compatibility runtime for **Google Antigravity**, running Antigravity'

## 星数曲线

```mermaid
xychart-beta
    title "monsterbag293-cloud/Antigravity-Android 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6 --> 46
    line [9, 10, 13, 14, 16, 17, 24, 25, 27, 29, 30, 31, 33, 36, 37, 40, 43, 43]
```

2026-11-24 9 → 2026-12-23 43（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `38f3a799d31d` · [字段定义](../../DATASET.md)*
