# kilolonion/agent-vscreen

⭐ 420 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给 AI agent 一个安卓后台副屏，代为操作应用不占主屏**

在 Android 11+ 手机上创建不可见的虚拟显示屏，手机、电脑或云端的 AI agent 可在其上打开并操作应用（点击、滑动、输入、按键并校验），用户同时正常使用手机。接入方式为 vscan CLI、MCP 或 HTTP，模型无关，应用本身不调用模型；权限来自 Shizuku 或 root。提供浮窗实时查看与接管、按 agent 的 token 与权限表、高风险操作需生物识别/PIN 确认；本机感知用只读无障碍加 PP-OCRv6/ML Kit OCR。分发以 APK 为主，另可从源码构建（需 JDK 21 与 Android SDK）。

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

- 隔离虚拟显示屏上的后台应用操作，支持接管与停止浮窗
- CLI / MCP / HTTP 三种传输接入，模型无关
- 按 agent 的 token 与 6 行权限表，支付等操作需生物识别/PIN
- 只读无障碍+本机 OCR（PP-OCRv6 / ML Kit）的感知与时间线回放

## 适用场景

- 让电脑或云端的 agent 代我在手机上操作应用，同时继续看自己的内容
- 给不同 agent 分配不同操作权限并随时接管
- 通过 Tailscale 或 SSH 从私有网络远程驱动手机任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
> L20: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L32: - **Any agent, any model**: anything speaking CLI, MCP, or HTTP can connect; the app itself calls no model for them

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 196 --> 440
    line [216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292, 293, 298, 304, 309, 312, 315, 320, 336, 362, 376, 404, 420, 420]
```

2026-12-04 216 → 2027-01-02 420（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fb9e7f5cf68e` · [字段定义](../../DATASET.md)*
