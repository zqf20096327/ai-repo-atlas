# Attc-Config-Technician/Attc-Code

⭐ 19 · C · GPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/Attc-Config-Technician/Attc-Code) · [官网](https://attc-config-technician.github.io/Attc-Code/) · 个人维护

**在 Android 上运行 Ubuntu 24.04 与五个 AI 编码 CLI 的终端应用**

Attc Code 通过 proot 在 Android 手机（arm64, Android 8+，无需 root）上启动真实的 Ubuntu 24.04 用户态，内置终端选择器可一键运行多个 AI 编码 CLI：opencode（含 Zen 模型）、Claude Code（经应用内网关）、Codex、Kimi Code、Antigravity，各 CLI 独立 PTY 与窗口并可并行切换。应用还提供本地 MFCC+DTW 唤醒词（离线）、土耳其语语音输入转写、Shizuku 手机控制桥接，以及适配手机的多行按键与缩放终端。限制：仅 arm64；语音依赖设备语音服务；需要联网下载基础系统与 CLI。通过 APK 或 F-Droid 仓库安装，GPL-3.0-or-later 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- proot 运行真实 Ubuntu 24.04 arm64，apt/Python/Node/Git/编译器原生可用
- 五个 AI 编码 CLI 一键启动，独立 PTY 会话可并行切换
- 完全离线的自定义唤醒词（MFCC+DTW，三段录音训练）
- Shizuku 桥接让 agent 控制手机：开应用、媒体、点击、截屏

## 适用场景

- 在手机上直接使用 Claude Code、Codex 等 AI 编码终端
- 没有电脑时通过手机运行 Linux 环境写代码
- 用语音唤醒并口述指令给正在运行的编码 agent
- 在一个应用里并行管理多个 CLI 会话

## 场景标签

`编码 Agent` `语音识别` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: Attc Code boots a real **Ubuntu 24.04 arm64** userland on your phone with proot. Inside it, you can run the AI codi
> L33: |CLI|What it gives you|
> L36: |**Claude Code**|Anthropic's coding CLI through the in-app gateway|

## 星数曲线

```mermaid
xychart-beta
    title "Attc-Config-Technician/Attc-Code 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-22"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 18, 19, 19]
```

2026-11-23 17 → 2026-12-22 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4eb8d5c85a94` · [字段定义](../../DATASET.md)*
