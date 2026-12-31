# Yasine8710/orbit

⭐ 295 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Yasine8710/orbit) · [官网](https://orbit-sandy-two-36.vercel.app) · 个人维护

**Windows/Linux 桌面划词 AI 助手：选中文字即调 AI 处理**

以 Rust 编写的桌面工具：在任意应用中选中文字后按快捷键弹出环形菜单，调用 AI 完成 Fix（拼写语法修正）、Translate（111 种语言）、Simplify、Summarize、Rewrite、Explain 等操作，结果以卡片显示在指针旁，确认后才替换原文。AI 后端需自行接入：Gemini/OpenAI/Anthropic 用 API key，Ollama 本地运行可离线，或填任意 OpenAI 兼容服务器地址。附加 OCR 取屏上文字、朗读、随处聊天与实验性电脑控制；API key 本地加密存储，无追踪。安装包约 5.5 MB，未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词快捷键弹出环形菜单，按内容长度自动排序动作
- 支持 Gemini/OpenAI/Anthropic/自定义 OpenAI 兼容服务器与本地 Ollama
- OCR 抓取屏幕图片中的文字，朗读与 111 种语言翻译
- API key 本地加密，Ollama 模式下文本不出本机

## 适用场景

- 在任意应用里选中文字后直接修正语法或翻译
- 用本地 Ollama 离线处理文本，内容不离开电脑
- 从图片或视频画面中抓取文字
- 任意位置随想随问的快捷聊天

## 场景标签

`AI 助手` `OCR` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L17: With Orbit it stays where it is. Select text in almost any app, press Ctrl Alt Space and pick what you want. The an
> L89:  Bring your own AI. The cursor pulls the lever of a slot machine and gets Claude, Gemini, OpenAI and Ollama, which 

## 星数曲线

```mermaid
xychart-beta
    title "Yasine8710/orbit 星数(近 10 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 249 --> 299
    line [253, 263, 275, 284, 285, 289, 291, 292, 295, 295]
```

2026-12-19 253 → 2026-12-31 295（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cd51c9d50855` · [字段定义](../../DATASET.md)*
