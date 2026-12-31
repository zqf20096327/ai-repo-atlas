# kilolonion/agent-vscreen

⭐ 404 · Kotlin · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给 AI agent 提供安卓后台虚拟副屏，代你操作应用**

在安卓手机上创建一个不可见的虚拟显示屏，让手机本地、电脑或云端的 agent 在副屏上打开应用、点击、滑动、输入并逐步校验，主屏保持不受干扰；悬浮窗实时显示 agent 动作并支持接管/停止。通过 Shizuku（或 root）获得权限，提供 CLI / MCP / HTTP 三种接入方式，模型无关——应用本身不为 agent 调用任何模型。含逐 agent 令牌与权限表、支付等高危操作生物识别确认、本地 OCR 感知等机制。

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

- 隔离虚拟屏后台执行：打开应用、点击、滑动、输入并逐步校验
- CLI / MCP / HTTP 三种传输，模型无关，应用自身不调用模型
- 逐 agent 令牌、6 档权限表、高危操作生物识别/PIN 确认
- 端上 OCR（PP-OCRv6 / ML Kit）感知与时间线回放

## 适用场景

- 让手机上的 agent 在后台副屏操作应用，同时自己继续用主屏
- 把电脑或云端 agent 接入手机进行应用自动化
- 通过 Tailscale/SSH 在私有网络远程控制手机上的 agent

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 191 --> 423
    line [210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292, 293, 298, 304, 309, 312, 315, 320, 336, 362, 376, 404]
```

2026-12-02 210 → 2026-12-31 404（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6045467d6bcd` · [字段定义](../../DATASET.md)*
