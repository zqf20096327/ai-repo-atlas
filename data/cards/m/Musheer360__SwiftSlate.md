# Musheer360/SwiftSlate

⭐ 719 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Musheer360/SwiftSlate) · 个人维护

**Android 全局 AI 文本转换助手：任意输入框用触发词即时改写**

通过 Android 无障碍服务实现的系统级文本助手：在任何应用输入框末尾键入触发词（如 ?fix、?formal、?translate:es）即可将文本发送到配置的 AI 提供商，生成结果直接原位替换原文，处理期间显示内联 spinner。内置 9 个 AI 命令、动态翻译、5 个离线本地命令和 4 个剪贴板命令，命令均可编辑自定义；另提供无需无障碍权限的文本选择菜单入口。支持多 API key 轮换、AES-256-GCM 加密存储、40 语言界面、零遥测。文本替换类命令完全离线执行，无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无障碍服务监听全局输入，AI 结果用 ACTION_SET_TEXT 原位替换并带剪贴板回退
- 支持 Gemini、Groq 及任意 OpenAI 兼容端点，含 Ollama/LM Studio 本地模型
- 多 API key 轮换与 AES-256-GCM 加密存储
- 文本替换与剪贴板命令完全离线执行，无需 API key

## 适用场景

- 在聊天和邮件中随打随改错别字与语气
- 选中文本后从菜单一键翻译或润色
- 用离线触发词快速插入签名、地址等常用片段

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: ### System-wide AI text assistant for Android — powered by Gemini, Groq, and any OpenAI-compatible endpoint
> L64: Integrates at the system level via Android's Accessibility Service. Works in **most apps** — messaging, email, soci
> L79: Ships with Google Gemini, Groq, or connect **any OpenAI-compatible endpoint** — cloud providers, or **local LLMs** 

## 星数曲线

```mermaid
xychart-beta
    title "Musheer360/SwiftSlate 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 707 --> 721
    line [708, 711, 713, 714, 715, 716, 717, 719, 718, 719, 720, 719]
```

2026-11-26 708 → 2026-12-25 719（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `183db2afa44e` · [字段定义](../../DATASET.md)*
