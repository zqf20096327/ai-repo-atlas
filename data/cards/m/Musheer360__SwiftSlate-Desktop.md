# Musheer360/SwiftSlate-Desktop

⭐ 40 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Musheer360/SwiftSlate-Desktop) · 个人维护

**Windows 系统级 AI 文本变换工具：任意输入框触发即时改写**

面向 Windows 用户的系统级文本变换桌面工具：通过 Windows Raw Input API 在任意应用中捕获键盘输入，在文本末尾键入触发词（如 ?fix、?formal、?translate:es）即可调用 AI 提供方完成语法修正、语气改写、翻译等变换并原地替换。内置 9 个 AI 命令、3 个离线文本替换器与剪贴板命令，支持自定义命令。支持 Gemini、Groq 及任意 OpenAI 兼容端点，多 API key 轮换，托盘 UI 管理，热重载配置，SHA-256 校验的自动更新。限制：仅支持 Windows 10/11，AI 命令需 API key，shell 命令无沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统级键盘捕获（Raw Input API），任意应用中原地替换文本
- 支持 Gemini、Groq 及任意 OpenAI 兼容端点（Ollama/LM Studio/vLLM）
- 多 API key 轮换、限流与无效 key 自动处理
- 配置热重载与 SHA-256 校验的自动更新

## 适用场景

- 在聊天或邮件中输入触发词即时修正语法与语气
- 任意应用内快速翻译文本到指定语言
- 用 ?date/?time/?ip 等离线命令即时插入日期、时间或公网 IP
- 接入本地 Ollama/LM Studio 端点进行文本变换

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Type a trigger like **`?fix`** at the end of any text, in any app, and watch it get replaced — instantly.
> L61: Ships with Google Gemini, Groq, or connect **any OpenAI-compatible endpoint** — cloud providers, or **local LLMs** 
> L192: |**Custom (OpenAI-compatible)**|Any model your endpoint supports|Works with Ollama, LM Studio, vLLM, any `/v1/chat

## 星数曲线

```mermaid
xychart-beta
    title "Musheer360/SwiftSlate-Desktop 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-03", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 34 --> 41
    line [35, 36, 37, 38, 39, 40, 40]
```

2026-11-25 35 → 2026-12-24 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fe22e5179dcb` · [字段定义](../../DATASET.md)*
