# kilolonion/agent-vscreen

⭐ 292 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**安卓后台虚拟屏，供各端 AI agent 操作手机应用**

Android 应用，在手机上创建不可见的虚拟显示屏，AI agent 可在其中打开并操作其他应用（点击、滑动、输入、按键并校验步骤），主屏幕不受占用；悬浮窗实时镜像并可随时接管或停止。提供 vscreen CLI、MCP 与 HTTP 三种接入方式，每个 agent 有独立 token 与权限表，支付等高风险操作需本机生物识别/PIN 确认。要求 Android 11+ 与 Shizuku（或 root），手机端不运行任何 AI 模型。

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

- 虚拟屏后台执行：应用在隔离显示屏中运行，主屏可继续使用
- CLI / MCP / HTTP 三种协议接入，模型无关
- 本地 OCR（PP-OCRv6 / ML Kit）与屏幕变化感知、时间线回放
- 按 agent 的 token 与 6 行权限表，高风险操作需生物识别/PIN 确认

## 适用场景

- 让手机、电脑或云端的 agent 在后台替我操作应用，同时我继续用手机
- 给多个 Android agent 各自分配权限并随时接管其操作
- 通过 Tailscale 私有网络远程驱动家中手机上的 agent

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
> L17: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L48: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 138 --> 306
    line [152, 155, 162, 164, 171, 172, 178, 191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292]
```

2026-11-20 152 → 2026-12-19 292（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5c8f862974f0` · [字段定义](../../DATASET.md)*
