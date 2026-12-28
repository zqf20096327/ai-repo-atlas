# kilolonion/agent-vscreen

⭐ 362 · Kotlin · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给手机/电脑/云端 AI agent 用的安卓后台虚拟屏**

在安卓手机上创建隔离的不可见虚拟显示屏，让 AI agent 在副屏上打开应用、点击、滑动、输入并逐步校验，用户主屏可继续使用。提供悬浮窗展示 agent 行为并支持随时接管或停止；按 agent 分配 token 与六级权限表，支付等高风险操作需生物识别/PIN 确认。通过 vscreen CLI、MCP 或 HTTP 连接，应用本身不调用模型。本地模式仅监听 127.0.0.1，远程经 Tailscale/SSH，公开 MCP 默认关闭。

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

- 在隔离虚拟屏上后台执行应用操作，主屏不被占用
- 悬浮窗显示 agent 行为，支持接管、停止与 ask/teach/handoff 交互
- 每个 agent 独立 token 与权限表，高风险操作需本机确认
- CLI / MCP / HTTP 三种接入方式，模型无关

## 适用场景

- 让手机上的 agent 在后台替我操作应用，同时我继续用手机
- 把电脑或云端的 agent 接到手机副屏执行任务
- 给不同 agent 设定不同权限并远程接管它

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L32: - **Any agent, any model**: anything speaking CLI, MCP, or HTTP can connect; the app itself calls no model for them
> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 180 --> 378
    line [196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292, 293, 298, 304, 309, 312, 315, 320, 336, 362]
```

2026-11-29 196 → 2026-12-28 362（+166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ccd0d7d9a424` · [字段定义](../../DATASET.md)*
