# niki914/zafiro

⭐ 433 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/niki914/zafiro) · 个人维护 · 中文 README

**Android 上的 BYOK AI Agent：跨应用执行任务**

运行于 Android 的 BYOK 智能体，通过 Phone-Use（无障碍树、截图、Shizuku 虚拟显示器）跨应用执行任务；内置支持 Skills、MCP、记忆与工作区，可原生运行 Shell、SSH 与 Python 3，通过 Py-Meta-Tool 扩展网页搜索等工具，还能编写 Xposed 代码即时生效。面向需要在本机自动化操作的用户，安装需下载 Release 或用 Android Studio/JDK 17 从源码构建，部分功能需 Root 与 LSPosed。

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

- Phone-Use 跨应用执行任务，Shizuku 虚拟显示器支持后台运行
- BYOK 接入 OpenAI、Anthropic、Gemini、DeepSeek、OpenRouter 等
- 支持 Skills、MCP、memory，并可自身作为 MCP server 暴露
- LSPosed 接管系统语音助手（Breeno/XiaoAi），需 Root

## 适用场景

- 让 Agent 在手机后台代为操作应用完成任务
- 在设备上原生运行 Shell/SSH/Python 做自动化
- 通过 LSPosed 让系统语音助手调用 Zafiro 回答问题

## 场景标签

`GUI 自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: Zafiro is an intelligent BYOK Agent with elegant UI design, running on Android.
> L27: Zafiro is more than just a chatbot—it can perform tasks across apps through Phone-Use, with full support for Skills
> L41: - **Out-of-the-Box** - built-in BYOK support for OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter, etc.

## 星数曲线

```mermaid
xychart-beta
    title "niki914/zafiro 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 375 --> 438
    line [380, 385, 391, 392, 393, 397, 401, 403, 405, 406, 407, 409, 413, 414, 415, 418, 421, 422, 425, 428, 429, 433]
```

2026-11-20 380 → 2026-12-19 433（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ec09857e6b75` · [字段定义](../../DATASET.md)*
