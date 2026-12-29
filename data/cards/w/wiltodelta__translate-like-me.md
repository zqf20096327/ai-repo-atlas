# wiltodelta/translate-like-me

⭐ 20 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/wiltodelta/translate-like-me) · [官网](https://wiltodelta.com/projects/translate-like-me/) · 个人维护 · 中文 README

**Mac 菜单栏应用：热键光标处听写、改写与就地翻译**

面向 Mac 用户的输入辅助应用：按住按键在光标处听写（本地语音识别，自动检测语言），选中文本后按快捷键原地改写或翻译，改写与翻译按用户预设的写作风格生成。听写使用 Fluid Speech Pro、Whisper 或 Qwen3-ASR 本地运行；改写和翻译可用本地 MLX 模型（按内存选择 Gemma 4 E2B/12B），或通过 Claude Code、Codex、Grok Build、Antigravity 的官方 CLI。需要 Apple silicon 与 macOS 15+，支持 Homebrew 安装或 Xcode/Rust 源码构建。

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

- 按住 Right Option 在光标处本地听写，离线可用，支持自定义词汇替换
- 选中文本快捷键就地改写/翻译，最多三组语言对并各自绑定风格
- 本地模型（MLX/Gemma 4）或经官方 CLI 使用 Claude Code、Codex、Grok Build、Antigravity
- 无服务器、无遥测，插入后恢复剪贴板，结果可恢复复制

## 适用场景

- 写邮件或回复时口述草稿再一键润色成文
- 阅读或撰写外语文本时就地翻译成自己的语言
- 为工作、朋友分别设置改写风格预设与快捷键
- 离线环境下完成听写与本地翻译

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: It works where you write. Hold a key to dictate at the cursor, or select text
> L106: Dictation runs locally with Fluid Speech Pro, Whisper, or Qwen3-ASR, with no account or API key.
> L107: For translation and Rewrite, choose a local model or use Claude Code, Codex,

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/translate-like-me 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-30 20 → 2026-12-29 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3fe5b752916d` · [字段定义](../../DATASET.md)*
