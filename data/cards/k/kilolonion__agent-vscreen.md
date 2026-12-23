# kilolonion/agent-vscreen

⭐ 309 · Kotlin · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**安卓后台虚拟屏运行时：让任意 AI agent 替你操作应用**

在 Android 11+ 设备上创建隔离的虚拟显示屏，AI agent 可在其中打开应用、点击、滑动、输入并校验结果，主屏不受干扰；悬浮窗实时镜像并支持长按接管。需 Shizuku（或兼容分支）或 Root 授权，手机本身不运行任何模型，通过 vscreen CLI、MCP 或 HTTP 接入任意 agent。提供每 agent 令牌与权限表、高危操作生物识别确认，远程连接支持 Tailscale/SSH，源码构建需 JDK 21 与 Android SDK。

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

- 在隔离虚拟显示屏上后台执行应用操作，主屏不受干扰
- 支持 vscreen CLI、MCP、HTTP 三种接入方式，模型无关
- 每 agent 独立令牌与 6 行权限表，支付等高危操作需生物识别/PIN 确认
- 集成端上 OCR（PP-OCRv6 / ML Kit）与只读无障碍用于屏幕感知

## 适用场景

- 让手机、电脑或云端的 agent 在后台代为操作手机应用
- 边用手机阅读/浏览，边让 agent 并行完成任务并随时接管
- 多 agent 通过一套授权分别驱动后台屏幕

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: Agent-VScreen opens and drives other apps on an invisible virtual display so your main screen stays untouched. A sm
> L48: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 150 --> 323
    line [164, 171, 172, 178, 191, 196, 208, 210, 215, 216, 220, 226, 242, 246, 260, 263, 272, 278, 279, 284, 289, 291, 292, 293, 298, 304, 309]
```

2026-11-24 164 → 2026-12-23 309（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3607c333b560` · [字段定义](../../DATASET.md)*
