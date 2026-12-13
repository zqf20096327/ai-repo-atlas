# kilolonion/agent-vscreen

⭐ 272 · Kotlin · MIT · 推送 2026-12-11 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**安卓后台虚拟副屏：让手机/电脑/云端 AI agent 操作应用不占主屏**

在 Android 手机上创建不可见的虚拟显示屏，供任何 AI agent 在后台打开并驱动其他应用（点击、滑动、输入、按键并逐步校验），主屏使用不受影响；悬浮窗实时显示 AI 操作，支持长按接管或停止。手机本身不运行任何 AI 模型，通过 vscreen CLI、MCP 或 HTTP 接入 agent；按 agent 分配 token 与权限表，支付等高风险操作需生物识别/PIN 确认。需要 Android 11+ 与 Shizuku 或 root 权限，官方提供 APK，也支持源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在隔离虚拟显示屏上执行应用操作，不接管 adb 或无线调试
- 支持 vscreen CLI / MCP / HTTP 三种接入方式，模型无关
- 每 agent 独立 token 与 6 行权限表，高风险操作需本机生物识别/PIN 确认
- 本地只监听 127.0.0.1，远程经内置 Tailscale/SSH 或实验性公共 MCP

## 适用场景

- 让手机端或云端 agent 在后台操作应用，同时继续使用手机
- 阅读网页时让 agent 代为设置闹钟等操作
- 为多个 Android agent（Minis、Eta、RikkaHub、Muse 等）统一提供操作通道

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L46: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 25 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 47 --> 292
    line [67, 78, 107, 125, 131, 152, 155, 162, 164, 171, 172, 178, 191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272]
```

2026-11-14 67 → 2026-12-13 272（+205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `09ffa94de1a8` · [字段定义](../../DATASET.md)*
