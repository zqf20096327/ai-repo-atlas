# lumtekvn/lumreels

⭐ 1,073 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lumtekvn/lumreels) · [官网](https://reels.lumtek.net) · 组织维护

**文字转 9:16 竖版视频工具：AI 编写场景并渲染 MP4**

LumReels 把一段文字转成 160+ 种风格之一的视频：AI 为内容编写全新的 HTML/SVG/WebGL 动画场景，自查预览帧后渲染为带音乐与英语/越南语配音的 MP4。支持自备素材剪辑（Whisper 转写、AI 剪口播）、最长 4 小时长视频切条、B-roll 推荐、越南语带货视频模板。提供 MCP server、CLI 和 REST 接口供 AI agent 调用。依赖 Node 22+、ffmpeg、Chrome/Chromium 与 git；AI 场景生成可用 Anthropic 密钥、Claude Code 或本地模型（Ollama/LM Studio）。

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

- AI 为每条内容编写全新 HTML/SVG/WebGL 场景并自查预览帧后渲染
- 音乐与音效本地合成，英语/越南语配音本地生成（Kokoro/VieNeu）
- 提供 MCP、CLI、REST 三种接口供 agent 创建、预览、渲染、排期视频
- 支持自备素材剪辑、长视频切条（0–100 打分）与 B-roll 建议

## 适用场景

- 把一段文字快速做成竖版短视频发布到 TikTok/YouTube
- 把播客或直播录像切成可独立观看的短条
- 越南语卖家用商品图生成带配音的带货视频
- 让 Claude Code/Codex 等 agent 通过 MCP 批量产出视频

## 场景标签

`视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L13:  LumReels turns a piece of text into a video in one of 160+ styles: the AI codes a brand-new animated scene for you
> L46: No stock footage and no drag-and-drop templates. The AI reads a written description of the style and **codes a bran
> L54: |🤖 **Built for AI agents**|MCP server, CLI and REST. Claude, Codex or any agent can create a video, submit a scene,

## 星数曲线

```mermaid
xychart-beta
    title "lumtekvn/lumreels 星数(近 18 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 764 --> 1090
    line [791, 821, 848, 900, 925, 948, 964, 973, 981, 988, 1000, 1006, 1018, 1033, 1054, 1058, 1063, 1063]
```

2026-12-14 791 → 2027-01-02 1,063（+272）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `893dca2d9d6d` · [字段定义](../../DATASET.md)*
