# kilolonion/agent-vscreen

⭐ 336 · Kotlin · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给手机/电脑/云端 AI agent 提供安卓后台副屏的执行环境**

在 Android 11+ 手机上创建一个不可见的虚拟显示器，供手机本地、电脑或云端的 AI agent 在其上打开并操作应用（点按、滑动、输入、校验步骤），主屏幕不受占用。提供悬浮窗实时显示 agent 动作并支持随时接管或停止，按 agent 分配 token 与分级权限表，支付等高风险操作需生物识别/PIN 确认。连接方式为 vscreen CLI、MCP 或 HTTP，权限来源为 Shizuku 或 Root；手机端本身不运行任何 AI 模型。分发形式为 APK，另可从源码构建。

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

- 隔离虚拟屏上的后台应用操作与逐步校验，主屏不被占用
- CLI / MCP / HTTP 三种接入方式，模型无关，手机端不运行 AI 模型
- 按 agent 的 token 与 6 行分级权限表，高风险操作需生物识别/PIN 确认
- 本地 OCR（PP-OCRv6 / ML Kit）与只读无障碍服务提供屏幕感知

## 适用场景

- 让 AI agent 在手机后台设置闹钟、操作应用，同时自己继续用手机
- 通过 Tailscale 让电脑或云端的 agent 远程操控手机应用
- 为每个 agent 单独设置可操作范围并在悬浮窗随时接管

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
> L20: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L32: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 164 --> 334
    line [178, 191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292, 293, 298, 304, 309, 312, 315, 320]
```

2026-11-27 178 → 2026-12-26 320（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `eb4f5d72c91e` · [字段定义](../../DATASET.md)*
