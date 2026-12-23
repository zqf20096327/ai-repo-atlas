# monsterbag293-cloud/Antigravity-Android

⭐ 43 · Kotlin · 推送 2026-12-22 · [GitHub](https://github.com/monsterbag293-cloud/Antigravity-Android) · [官网](https://github.com/monsterbag293-cloud/Antigravity-Android/releases) · 组织维护

**Google Antigravity 的非官方 Android 移植客户端，手机上运行 agent 工作区**

把 Google Antigravity 的自主 agent 环境与工作区以原生 Android 应用形式移植到手机和平板：在无特权的 Debian 12 PRoot 容器内运行官方未修改的 language_server 二进制、Python 3.12、Node.js v22 与 Git，支持本地项目存储、语音输入（SpeechRecognizer）、Swarm 与定时自动化、远程 HTTP/SSE MCP 服务器与 skills，并提供 Stable/Nightly 双通道更新（SHA-256 校验）。为 ARMv8.0 缺 LSE 的设备捆绑 QEMU 兼容模式；README 明确声明为社区非官方项目，与 Google 无关联，使用存在 ToS 与账号风险。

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

- ARM64 PRoot 容器内运行官方 language_server 与 Python/Node.js/Git
- 支持 BYOK API key、远程 MCP 服务器与 skills 扩展
- Stable 与 Nightly 双通道并行安装，SHA-256 校验的应用内更新
- 为旧 ARMv8.0 设备提供 QEMU 兼容模式

## 适用场景

- 在 Android 手机/平板上运行 Antigravity agent 工作区
- 移动端管理本地项目并通过语音输入与 agent 对话
- 旧款 ARMv8.0 设备上尝试运行后端（兼容性因设备而异）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: An unofficial native Android port and mobile compatibility runtime for **Google Antigravity**, running Antigravity'
> L37: - **On-Device ARM64 PRoot Runtime (`2.40.0` Stable · `2.41.1` Nightly Beta):** Runs the official `language_server`,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9e86c353b494` · [字段定义](../../DATASET.md)*
