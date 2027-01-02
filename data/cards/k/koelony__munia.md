# koelony/munia

⭐ 44 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/koelony/munia) · [官网](https://koelony.com/munia/) · 组织维护 · 中文 README

**macOS/Windows/Android 语音输入工具：说按即转文字、润色并翻译**

Munia 是一款开源（MIT）语音键盘应用，覆盖 macOS、Windows 与 Android。用户在任意应用中按快捷键或 Android 悬浮球说话，应用将语音转为文字，去除填充词、套用自纠错规则、添加标点并粘贴到输入位置；支持口述翻译、对高亮文本提问。架构上内嵌 whisper.cpp 做语音识别、llama.cpp server 做 AI 润色，一键下载模型并校验 SHA-256；也可接入任意 OpenAI 兼容服务器或自有云服务密钥。粤语（香港）场景提供微调模型与语言预设目录。曾以 Typelite、OraType 名称发布。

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

- 内嵌 whisper.cpp 语音识别与 llama.cpp server 本地润色，一键下载并校验模型
- 语言预设与路由机制：按识别语言自动套用该语言的书写规则
- 支持最多 3 个翻译目标语言，说话中按键切换
- 提供 Koelony 自研的香港粤语 Qwen3-ASR 微调模型

## 适用场景

- 在任意应用中用快捷键口述插入已清理标点的文字
- 粤语/普通话/英语混合口述并按语言路由书写规则
- 口述翻译或对高亮文本提问改写
- 完全本地运行、无遥测的隐私语音输入方案

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L19: Munia is a voice keyboard for macOS, Windows and Android. Hold or tap a shortcut (or use the
> L114: whisper.cpp handles speech recognition inside the app,
> L135: |Where speech and AI run|The Typeless cloud|Your computer, your own server, Koelony Cloud, or another cloud servic

## 星数曲线

```mermaid
xychart-beta
    title "koelony/munia 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 45
    line [29, 31, 32, 33, 34, 36, 38, 39, 40, 41, 43, 44, 44]
```

2026-12-04 29 → 2027-01-02 44（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4454185295f0` · [字段定义](../../DATASET.md)*
