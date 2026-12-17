# lumtekvn/lumreels

⭐ 848 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/lumtekvn/lumreels) · [官网](https://reels.lumtek.net) · 个人维护 · 中文 README

**给创作者与 AI agent 的文生竖版视频工具，AI 编码场景并渲染 9:16 MP4**

LumReels 将一段文本转为 1080×1920 竖版视频，160+ 种视觉风格，每种风格是一个文本规格文件而非视频模板；由 LLM（默认 Anthropic/Claude Code）为每条内容编写全新 HTML/SVG/WebGL 场景，并自查预览帧后修正，再合成带音乐、音效与英/越语配音的 MP4，渲染按时间纯函数确定性输出。另含口播剪辑、长视频切条、B-roll 推荐（beta），并提供 MCP server、CLI 与 REST 接口供 agent 调用。运行需 Node 22+、ffmpeg 与 Chrome，AI 场景写手为必需项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 为每条内容编写全新 HTML/SVG/WebGL 场景，无素材库与模板
- 160+ 风格、6 种音乐与约 30 个合成音效，配音本地运行（Kokoro/VieNeu）
- 提供 MCP server、CLI、REST 供 AI agent 创建、预览、渲染与定时投放
- 支持口播剪辑转写与长视频（最长 4 小时）自动切条为 reels（beta）

## 适用场景

- 把文字稿批量生成为多种风格的无脸解说短视频
- 让 Claude/Codex 等 agent 通过 MCP 定时生成视频并放入 Google Drive
- 把自己的口播长视频自动切条并重新构图成 9:16 短视频
- 给拍摄素材自动配 B-roll 与词级字幕

## 场景标签

`视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11:  LumReels turns a piece of text into a 1080×1920 vertical video in one of 160+ visual styles, with new styles added
> L12:  No stock footage and no drag-and-drop templates. The AI reads a written description of the style and codes a brand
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `dae2ffb1ce16` · [字段定义](../../DATASET.md)*
