# niki914/zafiro

⭐ 439 · Kotlin · MIT · 推送 2026-12-19 · [GitHub](https://github.com/niki914/zafiro) · 个人维护 · 中文 README

**Android 上的 BYOK Agent：手机操控、工具调用与本地 Shell/Python 执行**

运行在 Android 设备上的 BYOK Agent 应用，通过 Phone-Use 跨应用执行任务，支持 Skills、MCP、memory 与 workspace，内置 OpenAI、Anthropic、Gemini、DeepSeek、OpenRouter 等 API 接入。可原生运行 Shell、SSH 与 Python 3，支持动态编写 Xposed 代码并即时生效（需 Root），可经 LSPosed 接管系统语音助手。构建需 Android SDK 与 JDK 17，面向 Android 8+ 设备。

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

- Phone-Use 跨应用执行任务，Shizuku 虚拟显示屏支持后台运行
- BYOK 接入 OpenAI、Anthropic、Gemini、DeepSeek、OpenRouter 等
- 内置 Shell、SSH、Python 3 执行与 Py-Meta-Tool 可扩展工具集
- LSPosed 动态编写 Xposed 代码，可接管 Breeno/XiaoAi 语音助手

## 适用场景

- 让 Agent 在手机上代为操作应用、搜索或下载文件
- 通过 SSH 连接远程开发机执行命令
- 移除应用内广告等自定义 Xposed 补丁
- 把手机作为 MCP server 暴露给编码 Agent

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: Zafiro is an intelligent BYOK Agent with elegant UI design, running on Android.
> L27: Zafiro is more than just a chatbot—it can perform tasks across apps through Phone-Use, with full support for Skills
> L41: - **Out-of-the-Box** - built-in BYOK support for OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter, etc.

## 星数曲线

```mermaid
xychart-beta
    title "niki914/zafiro 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 388 --> 443
    line [392, 393, 397, 401, 403, 405, 406, 407, 409, 413, 414, 415, 418, 421, 422, 425, 428, 429, 433, 436, 435, 437, 439]
```

2026-11-24 392 → 2026-12-23 439（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7b8972c6e375` · [字段定义](../../DATASET.md)*
