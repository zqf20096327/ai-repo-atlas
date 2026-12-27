# koelony/munia

⭐ 41 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/koelony/munia) · [官网](https://koelony.com/munia/) · 个人维护 · 中文 README

**Mac/Win/Android 语音输入应用：按快捷键说话，文字直接落进当前应用**

Munia 是一个语音键盘应用：按住或点按快捷键说话，将语音转为文字，去除填充词、应用自纠错、加标点并粘贴到光标处，还支持翻译和针对高亮文本提问。内置 whisper.cpp 做识别、llama.cpp server 做 AI 润色，可一键下载适配硬件的模型并校验 SHA-256；也支持任意 OpenAI 兼容语音/聊天服务器与云 API。通过语言预设与路由机制区分口述语言，预设为 Markdown 文件可由社区贡献。MIT 开源，无遥测，账户可选。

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

- 按快捷键在任何应用中口述、润色并粘贴文字
- 内置 whisper.cpp 识别 + llama.cpp 润色，一键下载模型并校验 SHA-256
- 口述时最多切换 3 个翻译目标语言
- 语言预设为 Markdown 文件，社区可贡献粤语等预设

## 适用场景

- 在任何应用里用语音代替打字输入
- 说话同时实时翻译成目标语言粘贴
- 高亮文本后让 AI 改写或回答问题
- 粤语使用者的语音输入方案

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L19: Munia is a voice keyboard for macOS and Windows. Hold or tap a shortcut and speak. Munia turns your
> L99: whisper.cpp handles speech recognition inside the app,
> L106: Prefer a GPU computer on your network or a cloud key? Munia works with any OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "koelony/munia 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 26 --> 42
    line [27, 28, 29, 31, 32, 33, 34, 36, 38, 39, 40, 41, 41]
```

2026-11-28 27 → 2026-12-27 41（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d843494e94d3` · [字段定义](../../DATASET.md)*
