# kilolonion/agent-vscreen

⭐ 435 · Kotlin · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给手机/电脑/云端 AI agent 用的安卓后台虚拟副屏**

Android 应用，在手机上创建不可见的虚拟显示器，让 AI agent 在其上独立打开并操作应用（点击、滑动、输入、逐步校验），用户主屏幕不受影响；悬浮窗显示 agent 动作并可随时接管或停止。通过 CLI、MCP 或 HTTP 接入任意 agent，应用自身不调用模型。需 Android 11+ 与 Shizuku/Root 权限。提供 APK 安装与源码构建两种路径；本地模式仅监听 127.0.0.1，远程接入走 Tailscale/SSH，云端公共 MCP 默认关闭。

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

- 隔离虚拟显示器上的后台应用操作与逐步校验
- CLI / MCP / HTTP 三种接入方式，模型无关
- 每 agent 独立令牌与 6 行权限表，高风险操作需生物识别/PIN 确认
- 设备端 OCR（PP-OCRv6 / ML Kit）与屏幕变化感知、回放、后台监视

## 适用场景

- 让 agent 在后台设置闹钟或计时器，同时我继续用手机
- 把手机应用操作任务交给电脑或云端的 agent 执行
- 通过 Tailscale 私有网络远程连接家中手机的 agent

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fc4d5152bef3` · [字段定义](../../DATASET.md)*
