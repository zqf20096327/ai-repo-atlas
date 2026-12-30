# kilolonion/agent-vscreen

⭐ 376 · Kotlin · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**为 AI agent 提供安卓后台虚拟屏：独立显示屏上代操作应用**

在安卓手机上创建一个不可见的虚拟显示屏，供手机、电脑或云端运行的 AI agent 在其上打开应用、点击、滑动、输入并逐步验证，主屏保持不受干扰；悬浮窗实时展示 agent 操作并支持一键接管或停止。接入方式覆盖 CLI、MCP 与 HTTP，权限来源为 Shizuku 或 root，要求 Android 11+。内置按 agent 的 token 与六级权限表，支付等高风险操作需本机生物识别/PIN 确认；应用自身不调用模型。提供 APK 安装与源码构建（JDK 21 + Android SDK）。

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

- 虚拟显示屏上后台执行点击/滑动/输入并逐步验证，不占用 adb 或无线调试
- 只读无障碍+端侧 OCR（PP-OCRv6/ML Kit）感知屏幕变化，支持缩放、回放与后台监视
- 按 agent 独立 token 与 6 行权限表，高风险操作需本机生物识别/PIN 确认
- 模型无关：任何支持 CLI/MCP/HTTP 的 agent 均可接入

## 适用场景

- 让手机上的 agent 在后台屏幕开计时器等应用，同时自己继续用主屏
- 电脑或云端的 agent 通过 MCP 远程操作手机应用
- 授权 agent 执行任务但保留随时接管、提问与教学的能力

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 192 --> 392
    line [208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292, 293, 298, 304, 309, 312, 315, 320, 336, 362, 376]
```

2026-12-01 208 → 2026-12-30 376（+168）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0e71d0925476` · [字段定义](../../DATASET.md)*
