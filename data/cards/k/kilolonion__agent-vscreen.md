# kilolonion/agent-vscreen

⭐ 362 · Kotlin · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给手机/电脑/云端 AI agent 用的安卓后台虚拟屏**

在安卓手机上创建不可见的虚拟显示屏，让本地、电脑或云端的 AI agent 在其上打开并操作应用（点击、滑动、输入、验证），主屏不被占用；浮窗实时展示 AI 操作并支持一键接管或停止。通过 vscreen CLI、MCP 或 HTTP 接入，模型无关，应用本身不调用模型。权限按 agent 独立分配，支付等高风险操作需手机端生物识别/PIN 确认。需要 Android 11+ 及 Shizuku 或 root 权限，提供 APK 安装与源码构建两种方式。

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

- 隔离虚拟屏上的后台执行：开应用、点击、滑动、输入并逐步验证
- 支持 vscreen CLI / MCP / HTTP 三种接入方式，应用自身不调用模型
- 按 agent 的 token 与 6 行权限表，高风险操作需生物识别/PIN 确认
- 本地/私有远程（Tailscale、SSH）/公共 MCP 三档连接模式

## 适用场景

- 让手机上的 agent 在后台替我操作应用，不打断我刷网页
- 把电脑或云端的 agent 接入我的手机来执行任务
- 控制每个 agent 能看哪些应用、能做哪些操作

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
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 177 --> 350
    line [191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292, 293, 298, 304, 309, 312, 315, 320, 336]
```

2026-11-28 191 → 2026-12-27 336（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5277e2d1231b` · [字段定义](../../DATASET.md)*
