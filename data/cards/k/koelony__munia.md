# koelony/munia

⭐ 33 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/koelony/munia) · [官网](https://koelony.com/munia/) · 个人维护 · 中文 README

**macOS/Windows 语音键盘：按键说话，润色后文本直接落位**

以快捷键触发的语音输入工具：按住或点按快捷键说话，将语音转为文本，去除填充词、应用自纠错、补标点并粘贴到光标处，还支持翻译选中文本与提问。内置 whisper.cpp 做语音识别、llama.cpp server 做 AI 润色，一键下载模型并做 SHA-256 校验；也可接入任意 OpenAI 兼容服务器或自有云服务密钥。按语言预设（Markdown 文件）+ 路由机制区分所讲语言，应用各自规则。提供 DMG/EXE 安装包、便携版与源码构建（Rust/Node/CMake）。隐私上无账号、无遥测。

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

- whisper.cpp 本地识别 + llama.cpp 本地润色，Apple Silicon 与带独显的 Windows 一键装模型
- 语言预设路由：按检测语言与提示词（如粤语语气词）套用对应书写规则
- 翻译目标语言可在录音中按 Shift 实时切换（最多 3 个）
- 无账号、无遥测、无历史记录，音频只流向用户指定位置

## 适用场景

- 在任意应用里用语音输入并自动润色成干净文本
- 说粤语/普通话等语言时按语言套用各自的书写规范
- 口述内容即时翻译成另一语言替换选中文本
- 在本地或自有 GPU 服务器上跑语音与润色模型，避免云端

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L17: Munia is a voice keyboard for macOS and Windows. Hold or tap a shortcut and speak. Munia turns your
> L97: whisper.cpp handles speech recognition inside the app,
> L104: Prefer a GPU computer on your network or a cloud key? Munia works with any OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "koelony/munia 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 26 --> 34
    line [27, 28, 29, 31, 32, 33, 33]
```

2026-11-28 27 → 2026-12-12 33（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ad8a7b0e45a6` · [字段定义](../../DATASET.md)*
