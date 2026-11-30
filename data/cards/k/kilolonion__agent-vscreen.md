# kilolonion/agent-vscreen

⭐ 208 · Kotlin · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给手机/电脑/云端 AI agent 用的安卓后台虚拟副屏**

安卓应用（Android 11+，需 Shizuku 或 root），在不可见的虚拟显示器上打开并操作其他应用，主屏幕不受影响；悬浮窗实时展示 agent 动作，用户可随时接管或停止。通过 vscreen CLI、MCP 或 HTTP 接入任意 agent，手机上不运行任何 AI 模型（model-agnostic）。内置端上 OCR（PP-OCRv6/ML Kit）、每 agent 独立 token 与权限表，支付等高风险操作需生物识别/PIN 确认；远程接入走 Tailscale/SSH，公开 MCP 默认关闭。提供 APK 安装包，也可从源码构建（需 JDK 21 与 Android SDK）。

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

- 虚拟显示器上后台执行点击/滑动/输入/按键并逐步校验，主屏不受影响
- CLI / MCP / HTTP 三种接入方式，本地(127.0.0.1)/Tailscale 私有远程/公开 MCP
- 每 agent 独立 token 与 6 行权限表，高风险操作需生物识别/PIN 确认
- 悬浮窗实时镜像，长按可随时接管/停止，支持 ask/teach/handoff

## 适用场景

- 让手机上的 agent 在后台副屏操作应用，同时自己继续用手机
- 让电脑或云端的 agent 远程驱动安卓应用
- 需要人在环控制的手机自动化：随时接管、口令提问、密码交接

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L46: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 19 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 34 --> 223
    line [49, 56, 61, 65, 67, 78, 107, 125, 131, 152, 155, 162, 164, 171, 172, 178, 191, 196, 208]
```

2026-11-10 49 → 2026-11-30 208（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e98b34f57d71` · [字段定义](../../DATASET.md)*
