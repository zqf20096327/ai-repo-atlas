# yuga-hashimoto/and-code

⭐ 444 · Kotlin · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yuga-hashimoto/and-code) · [官网](https://yuga-hashimoto.github.io/and-code/) · 个人维护

**Android 原生 GUI，在手机上本地运行 AI 编程 agent**

AndCode 是一个 Android 原生 GUI 应用，用于在手机上运行 AI 编程 agent，支持 OpenCode、Claude Code、Google Antigravity、OpenAI Codex 四种。on-device 模式通过 PRoot 在本机安装 Alpine Linux 环境并自动下载 agent 二进制（SHA-256 校验），Antigravity 额外使用 Debian rootfs 兼容 glibc；也可远程连接 PC/Mac/Linux 上的 OpenCode 服务器，支持会话中途在本地与远程运行时间切换。提供 diff 审阅、工具审批、定时任务、语音输入、TTS、嵌入式终端等功能。安装途径为 F-Droid、Releases APK 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PRoot 本机运行时：自动安装 Alpine Linux、Git 等依赖与 agent 二进制并校验 SHA-256
- 四种 agent 支持，含 OpenCode 远程连接与 QR/mDNS 发现
- 会话中途本地/远程运行时切换（handoff）
- 定时 cron 提示、语音输入与唤醒词、agent 控制的 Guest Browser

## 适用场景

- 在无 PC 时于手机上与编程 agent 对话修改仓库代码
- 远程连接 PC 上的 OpenCode 继续或开始会话
- 定时自动执行提示并查看运行历史

## 场景标签

`编码 Agent` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L10: AndCode is a native Android GUI app that brings AI coding agents to your phone. Chat with OpenCode, Claude Code, Go
> L19: > AndCode is an independent, local-first graphical interface that installs or launches supported third-party comman

## 星数曲线

```mermaid
xychart-beta
    title "yuga-hashimoto/and-code 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 151 --> 470
    line [177, 220, 228, 229, 230, 234, 237, 241, 242, 247, 259, 277, 286, 305, 320, 331, 357, 367, 380, 389, 403, 412, 422, 427, 433, 441, 444]
```

2026-11-07 177 → 2026-12-07 444（+267）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `260dac70dbb7` · [字段定义](../../DATASET.md)*
