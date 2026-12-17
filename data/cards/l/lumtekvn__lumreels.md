# lumtekvn/lumreels

⭐ 900 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lumtekvn/lumreels) · [官网](https://reels.lumtek.net) · 组织维护 · 中文 README

**把文本生成为 9:16 竖版视频，供内容创作者与 AI 代理调用**

LumReels 读取一段文本，由 AI 按风格描述编写 HTML/SVG/WebGL 场景并渲染为 1080×1920 MP4，含音乐、音效与英文或越南语配音，内置 160+ 风格模板（文本文件定义调色板、字体与节拍）。支持本地录制素材剪辑（Whisper 转写+Claude 剪辑）、长视频拆条、B-roll 建议（Pexels/Pixabay）。提供 Web UI、CLI、REST 与 MCP server；场景生成依赖 Anthropic key 或 Claude Code，也可配置 OpenRouter/DeepSeek/Gemini/Ollama/LM Studio。安装需 Node 22+、ffmpeg、Chrome。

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

- 160+ 风格由 AI 现场编写 HTML/SVG/WebGL 场景而非模板套用
- MCP server、CLI 与 REST 三种接口供 AI 代理创建/提交/渲染视频
- 英文 Kokoro 与越南语 VieNeu 本地配音，edge-tts 兜底，混音至 −14 LUFS
- 自带素材剪辑（beta）：转写、剪停顿、词级字幕、人脸跟随 9:16 重构图

## 适用场景

- 把文章或新闻转成带配音的竖版短视频
- 代理定时任务：每天自动把新闻做成视频存入 Drive
- 把播客/直播录像切成多条独立成片的 reels
- 给自己拍的口播视频做自动剪辑与加字幕

## 场景标签

`视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11:  LumReels turns a piece of text into a 1080×1920 vertical video in one of 160+ visual styles, with new styles added
> L25: |🤖 **Built for AI agents**|MCP server, CLI and REST. Claude, Codex or any agent can create a video, submit a scene,

## 星数曲线

```mermaid
xychart-beta
    title "lumtekvn/lumreels 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 786 --> 853
    line [791, 821, 848]
```

2026-12-14 791 → 2026-12-17 848（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `819e569fa778` · [字段定义](../../DATASET.md)*
