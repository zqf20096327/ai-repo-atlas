# niki914/zafiro

⭐ 449 · Kotlin · MIT · 推送 2026-12-25 · [GitHub](https://github.com/niki914/zafiro) · 个人维护 · 中文 README

**Android 上的 BYOK 智能体应用，跨应用执行任务并支持电话操作与工具扩展**

运行于 Android 的 BYOK（自带密钥）Agent 应用，使用 Kotlin 与 Jetpack Compose 构建，经 Shizuku 运行。它通过无障碍树与截图操作手机应用界面完成任务，可在设备上原生运行 Shell、SSH 与 Python 3，支持 Skills、MCP、记忆与工作区扩展，并能通过 LSPosed 接管系统语音助手。需要用户提供各模型服务的 API 密钥；动态 Hook 与语音接管功能需要 Root 权限。提供 Release 下载与源码构建两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Phone-Use 通过 Shizuku 虚拟显示器在后台执行手机操作
- 支持 Skills、双向 MCP（可暴露为 MCP 服务器）、记忆与工作区
- 设备端原生运行 Shell/SSH/Python 3，并支持动态 Xposed Hook
- 敏感数据本地掩码与四级 Shell 命令审批策略

## 适用场景

- 让 Agent 代为操作手机应用（打开应用、点歌、点餐）
- 通过 SSH 连接远程开发机并执行 Shell/Python 任务
- 在手机上为应用编写 Xposed 模块去除广告
- 将手机作为 MCP 服务器接入编码 Agent

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L25: Zafiro is an intelligent BYOK Agent with elegant UI design, running on Android.
> L27: Zafiro is more than just a chatbot—it can perform tasks across apps through Phone-Use, with full support for Skills
> L41: - **Out-of-the-Box** - built-in BYOK support for OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter, etc.

## 星数曲线

```mermaid
xychart-beta
    title "niki914/zafiro 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 397 --> 453
    line [401, 403, 405, 406, 407, 409, 413, 414, 415, 418, 421, 422, 425, 428, 429, 433, 436, 435, 437, 439, 441, 443, 446, 449]
```

2026-11-28 401 → 2026-12-27 449（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `127fc7efdedf` · [字段定义](../../DATASET.md)*
