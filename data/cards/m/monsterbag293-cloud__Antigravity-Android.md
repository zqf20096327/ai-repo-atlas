# monsterbag293-cloud/Antigravity-Android

⭐ 43 · Kotlin · 推送 2027-01-01 · [GitHub](https://github.com/monsterbag293-cloud/Antigravity-Android) · [官网](https://github.com/monsterbag293-cloud/Antigravity-Android/releases) · 个人维护

**在 Android 本地运行 Google Antigravity 智能体工作区的非官方移植**

将 Google Antigravity 的自主智能体工作区以原生 Android 应用形式在手机/平板上本地运行的社区移植版：通过免特权 Debian 12 PRoot 容器在设备上运行官方 language_server 二进制（含 Python 3.12、Node.js v22、Git），无需云 VM 或 tethering 电脑。提供 Swarm 界面、定时自动化、语音输入、MCP 服务器接入、生物识别锁等功能；以 APK 分发（Stable/Nightly 双通道），源码构建需 JDK 17 与 Android SDK。v1.5.0 起进入维护模式，仅接收关键修复。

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

- PRoot 容器内本地运行官方 language_server 与 Python/Node.js/Git
- 支持 Swarm 界面、定时自动化与 Android 通知
- 接入远程 HTTP/SSE MCP 服务器、技能与 OAuth 流程
- 提供 Stable/Nightly 双通道更新与 SHA-256 校验

## 适用场景

- 在无电脑场景下于手机上使用 Antigravity 智能体工作区
- 本地管理项目文件并运行沙箱化 Linux 代码执行
- 通过定时自动化持续运行智能体任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L20: An unofficial native Android port and mobile compatibility runtime for **Google Antigravity**, running Antigravity'
> L47: - **On-Device ARM64 PRoot Runtime (`2.43.1`):** Runs the official `language_server`, Python 3.12, Node.js v22, and 
> L51: - **Swarm & Automations Support:** Full Swarm sidecar UI, persistent scheduled automations with conversation reuse,

## 星数曲线

```mermaid
xychart-beta
    title "monsterbag293-cloud/Antigravity-Android 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 47
    line [17, 24, 25, 27, 29, 30, 31, 33, 36, 37, 40, 43, 44, 45, 44, 43, 43]
```

2026-12-04 17 → 2027-01-02 43（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b6471b78ffa5` · [字段定义](../../DATASET.md)*
