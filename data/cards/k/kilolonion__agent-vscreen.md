# kilolonion/agent-vscreen

⭐ 289 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**安卓手机后台副屏：供手机/电脑/云端 AI agent 操作应用**

在 Android 11+ 手机上创建一个不可见的虚拟显示屏，AI agent 可在其上打开应用、点击、滑动、输入并校验每步操作，主屏不被占用；悬浮窗实时显示 agent 行为，长按可接管或停止。手机端不运行任何模型，通过 vscreen CLI、MCP 或 HTTP 接入任意 agent；支持每 agent 独立 token 与权限表、高风险操作生物识别确认。默认仅监听本机 127.0.0.1:18765，远程经内置 Tailscale、SSH 或实验性公共 MCP 通道。需 Shizuku 或 root 权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 隔离虚拟显示屏上执行应用操作，不占用 adb 或无线调试
- 接入方式为 vscreen CLI / MCP / HTTP，模型无关，手机端不运行 AI 模型
- 悬浮窗人机接管：长按 0.5 秒接管/停止，支持 ask、teach、handoff
- 每 agent 独立 token、6 行权限表，支付等高风险操作需生物识别/PIN 确认

## 适用场景

- 让手机、电脑或云端的 agent 在后台替我操作手机应用
- 主屏继续使用手机的同时让 agent 跑后台任务（如开计时器）
- 给多个本地 Android agent（Minis、Eta、RikkaHub、Muse）统一提供可操作的手机屏幕

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
> L15: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L46: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 109 --> 305
    line [125, 131, 152, 155, 162, 164, 171, 172, 178, 191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289]
```

2026-11-18 125 → 2026-12-17 289（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2b5185369ec4` · [字段定义](../../DATASET.md)*
