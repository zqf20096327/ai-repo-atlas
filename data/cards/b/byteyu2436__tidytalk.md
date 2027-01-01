# byteyu2436/tidytalk

⭐ 14 · Swift · MIT · 推送 2026-11-05 · [GitHub](https://github.com/byteyu2436/tidytalk) · [官网](https://tidytalk.zayen.dev/) · 个人维护 · 中文 README

**Mac 本地语音输入工具：按住说话，松开得到整理文本**

面向 macOS 用户的菜单栏语音输入工具：按住快捷键说话，松开后在本机用 SenseVoice 等语音模型识别转写，再由 AI 清理口头语、修正口误并补标点，粘贴到光标处，不总结不加内容。另支持会议双轨录音与说话人区分、实时字幕、文件与 YouTube/Bilibili 链接转写导出 TXT/SRT/Markdown。语音识别始终本机运行；文本整理可选 Ollama/LM Studio 本地模型、Apple Intelligence 或云端服务。需 macOS 26 及 Apple silicon，dmg 安装包发布，也可源码构建。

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

- 语音识别本机运行，默认 SenseVoice，可切换 Qwen3-ASR、Fun-ASR-Nano、Whisper 或 macOS 内置识别
- 文本整理后端可选 Ollama、LM Studio、Apple Intelligence 或任意 OpenAI 兼容服务（如 DeepSeek、OpenAI）
- 会议录音区分说话人、标记重叠发言，并可生成含决策与待办的 AI 摘要
- 支持文件/链接转写与输出语言设置（说一种语言写成另一种）

## 适用场景

- 在聊天、邮件、笔记、代码编辑器中用语音快速输入整理好的文本
- 录制会议并在本机保存录音、转写与 AI 摘要
- 为正在播放的视频或讲座开启本机实时字幕
- 将音视频文件或视频网站链接转写为带时间戳的字幕文件

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: Hold a shortcut and say a paragraph. When you let go, Tidytalk recognizes your speech on your Mac, uses AI to remove
> L18: - **Your data stays on your Mac.** Speech is recognized locally with SenseVoice, and recordings are never uploaded.
> L21: - **Local AI or cloud, your choice.** Pick Ollama, LM Studio, Cloud, or Apple Intelligence right in Settings; local

## 星数曲线

```mermaid
xychart-beta
    title "byteyu2436/tidytalk 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0b612f47030b` · [字段定义](../../DATASET.md)*
