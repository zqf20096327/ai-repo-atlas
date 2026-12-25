# wiltodelta/translate-like-me

⭐ 20 · Swift · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/wiltodelta/translate-like-me) · [官网](https://wiltodelta.com/projects/translate-like-me/) · 个人维护

**Mac 光标处听写、改写与就地翻译工具**

一款驻留菜单栏的 macOS 应用：按住热键在光标处插入语音转录（本地识别，离线可用），选中文本后用快捷键按个人写作风格改写或就地翻译，支持最多三组各带风格的语言对。改写与翻译可选本地模型（MLX，Gemma 4）或通过官方 CLI 使用 Claude Code、Codex、Grok Build、Antigravity。需 Apple silicon 与 macOS 15+；提供 Mac App Store 版（功能受限）、Homebrew cask 与源码构建三种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地听写：Fluid Speech Pro / Whisper / Qwen3-ASR，离线可用
- 改写与翻译可选本地模型或 Claude Code / Codex / Grok Build / Antigravity CLI
- 写作风格预设贯穿改写与翻译，支持自定义词汇表
- 无服务器、无遥测，插入后恢复原剪贴板内容

## 适用场景

- 按住快捷键把口述内容转成文字插入光标处
- 把粗略草稿按个人风格改写成可发送的消息
- 选中文本一键翻译成另一语言并保持自己的语气

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: One small Mac app for getting from a thought to a message you can send.
> L105: Dictation runs locally with Fluid Speech Pro, Whisper, or Qwen3-ASR, with no account or API key.
> L106: For translation and Rewrite, choose a local model or use Claude Code, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/translate-like-me 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bd14e0211ad7` · [字段定义](../../DATASET.md)*
