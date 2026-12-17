# bojieli/DoNotType

⭐ 58 · Swift · MIT · 推送 2026-12-01 · [GitHub](https://github.com/bojieli/DoNotType) · 个人维护

**结合屏幕上下文的语音听写工具，多平台**

开源语音听写应用：按住/点按快捷键说话，转录文本插入光标处；录制时在 500 ms 内捕获焦点应用的可访问性文本或截图作为上下文，用于正确拼写项目名、缩写与技术术语，录音内容始终是转录依据。提供 Dictate/Rewrite/Translate 三种模式，Rewrite 与 Translate 同时保留原始转录；支持 WAV/MP3/M4A/Opus 文件转录、本地个人词典、CLI 工具 dnt、失败重试与可选备用后端。用户自带 API key，无官方账号与服务器。macOS 提供 Homebrew 与签名安装包，Windows 需 dotnet 构建，iOS 需源码构建。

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

- 屏幕上下文用于拼写，录音作为转录依据
- 三种模式均保留原始转录，可检查随请求发送的提示与上下文
- Provider 可选：Gemini、OpenRouter、自托管 vLLM/llama.cpp 等
- 文件转录与 dnt CLI，支持摘要输出

## 适用场景

- 语音输入含专有名词的技术文档与代码提交信息
- 说一种语言、输出另一种语言的听写
- 把访谈/会议录音转录为纪要和行动项

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7:  Open-source voice dictation that keeps your wording by default,
> L171: |**Provider choice**|Google Gemini by default, OpenRouter, self-hosted vLLM or llama.cpp, and speech-recognition s
> L138: |Tap the platform shortcut and speak naturally, or hold it if you prefer.|While you speak, DoNotType captures a bo

## 星数曲线

```mermaid
xychart-beta
    title "bojieli/DoNotType 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 54 --> 59
    line [55, 56, 57, 58, 58]
```

2026-11-18 55 → 2026-12-17 58（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `fdde8f2bded3` · [字段定义](../../DATASET.md)*
