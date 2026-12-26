# koelony/munia

⭐ 41 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/koelony/munia) · [官网](https://koelony.com/munia/) · 个人维护 · 中文 README

**macOS/Windows 语音键盘：按快捷键说话即输出整洁文本**

开源（MIT）语音键盘应用，支持 macOS 与 Windows。按住快捷键说话后，将语音转为文本、去除填充词、按用户自校正如规则加标点，并粘贴到当前输入位置；同时支持口述翻译与对高亮文本提问。语音识别由内置 whisper.cpp 处理，文本润色由 llama.cpp server 处理，可一键按硬件下载模型（SHA-256 校验），也可接入任意 OpenAI 兼容服务器或自带云端 API key。账号可选、无遥测、不保存口述历史。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- whisper.cpp 本地语音识别 + llama.cpp 本地润色，一键按硬件下载模型
- 语言预设与路由：按所说话语自动套用对应语言的书写规则
- 翻译时最多 3 个目标语言，录音中按键即时切换
- 支持 OpenAI 兼容服务器（Ollama、LM Studio、Groq 等）与自带 key

## 适用场景

- 在任何应用中口述代替打字，自动生成整洁文本
- 说话即时翻译成多种语言并替换高亮文本
- 粤语/普通话/英语混合口述并按语言套用书写规则
- 对高亮文本提问如'改短一点'

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L19: Munia is a voice keyboard for macOS and Windows. Hold or tap a shortcut and speak. Munia turns your
> L99: whisper.cpp handles speech recognition inside the app,

## 星数曲线

```mermaid
xychart-beta
    title "koelony/munia 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 26 --> 42
    line [27, 28, 29, 31, 32, 33, 34, 36, 38, 39, 40, 41]
```

2026-11-28 27 → 2026-12-26 41（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4e8924a84c67` · [字段定义](../../DATASET.md)*
