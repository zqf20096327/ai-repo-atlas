# wiltodelta/translate-like-me

⭐ 20 · Swift · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/wiltodelta/translate-like-me) · [官网](https://wiltodelta.com/projects/translate-like-me/) · 个人维护 · 中文 README

**macOS 菜单栏应用：光标处听写、就地改写与翻译**

一款运行于菜单栏的 Mac 应用，按住快捷键即可在光标处插入语音转录，选中文本后用快捷键就地改写或翻译。听写使用 Fluid Speech Pro、Whisper 或 Qwen3-ASR 在本地运行，设置完成后可离线使用、无需账号或 API key；改写与翻译可选本地模型（MLX）或通过 Claude Code、Codex、Grok Build、Antigravity 的官方 CLI 完成。支持自定义词汇表、写作风格预设与最多三个翻译语言对。要求 Apple silicon 与 macOS 15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音听写（Fluid Speech Pro/Whisper/Qwen3-ASR），离线可用、无需 API key
- 选中文本就地改写与翻译，支持写作风格预设与自定义词汇表
- 改写与翻译引擎可选本地 MLX 模型或 Claude Code/Codex/Grok Build/Antigravity CLI
- 无服务器、无遥测，插入后自动恢复原剪贴板内容

## 适用场景

- 按住按键把口述内容直接转录到任意输入框
- 把粗略笔记改写成符合自己文风的消息
- 选中文本一键翻译成另一语言并保持个人风格

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L48: Hold **Right Option**, say what you want to write, and release to insert the
> L61: Select rough notes or a draft and press a **Rewrite** shortcut. It turns them
> L95: Dictation runs locally with Fluid Speech Pro, Whisper, or Qwen3-ASR, with no account or API key.

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/translate-like-me 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-24 20 → 2026-12-23 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e15d79e534c9` · [字段定义](../../DATASET.md)*
