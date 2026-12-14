# niki914/zafiro

⭐ 422 · Kotlin · MIT · 推送 2026-12-12 · [GitHub](https://github.com/niki914/zafiro) · 个人维护 · 中文 README

**Android 端 BYOK AI agent，可跨应用执行任务与手机控制**

运行于 Android 的 BYOK 智能体应用：除对话外，通过 Phone-Use 借助 a11y 树与截图在后台操作其他应用完成点歌、点餐等任务；内置 Shell、SSH 与本地 Python 3 运行时（Chaquopy），支持 Skills、MCP、记忆与工作区扩展，敏感数据脱敏并逐命令安全检查。需用户自备 API key，支持语音助手接管（Root+LSPosed）。安装途径为下载 Release 或源码构建（需 Android SDK/JDK 17）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Phone-Use 跨应用后台操作，含步骤可视化的迷你屏幕
- 本地原生运行 Shell 与 Python 3，可自封装工具并经 SSH 连接远程开发机
- 支持 Skills、MCP、记忆扩展，并可将自身暴露为 MCP server
- 经 LSPosed 接管系统语音助手（Breeno/小爱）

## 适用场景

- 让 agent 在手机后台代为打开应用、点歌、点餐
- 在设备上本地运行 Shell/Python 脚本完成网页搜索与文件下载
- 把手机 agent 能力作为 MCP server 接入自己的编码 agent
- 唤起系统语音助手时由 Zafiro 代答（需 Root）

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L25: Zafiro is an intelligent BYOK Agent with elegant UI design, running on Android.
> L27: Zafiro is more than just a chatbot—it can perform tasks across apps through Phone-Use, with full support for Skills
> L41: - **Out-of-the-Box** - built-in BYOK support for OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter, etc.

## 星数曲线

```mermaid
xychart-beta
    title "niki914/zafiro 星数(近 22 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 366 --> 427
    line [371, 376, 377, 380, 385, 391, 392, 393, 397, 401, 403, 405, 406, 407, 409, 413, 414, 415, 418, 421, 422, 422]
```

2026-11-15 371 → 2026-12-14 422（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `68985ab3ee5a` · [字段定义](../../DATASET.md)*
