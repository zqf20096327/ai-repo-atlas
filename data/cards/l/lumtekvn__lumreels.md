# lumtekvn/lumreels

⭐ 1,063 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lumtekvn/lumreels) · [官网](https://reels.lumtek.net) · 组织维护

**文本转竖屏视频工具：AI 编写场景并渲染带配音的 9:16 MP4**

Node.js 桌面/本地应用：输入文字后由 AI（默认 Claude）按 160+ 种风格文本模板编写全新的 HTML/SVG/WebGL 动画场景，自检预览帧后渲染为 MP4，附带本地合成的音乐、音效与英文/越南语配音（Kokoro/VieNeu，edge-tts 兜底）。支持剪辑自拍素材（Whisper 转录）、长视频切条、B-roll 推荐、越南语商品视频。提供 MCP server、CLI 与 REST API 供 agent 调用；本地模型（Ollama/LM Studio）可替代付费 API。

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

- AI 为每条内容编写全新 HTML/SVG/WebGL 场景并自检预览帧
- 音乐/音效本地合成、英文与越南语配音本地生成（edge-tts 兜底）
- MCP server、CLI 与 REST API 三种接入方式
- 支持自拍素材剪辑、最长 4 小时长视频切条与 B-roll 推荐

## 适用场景

- 把文章/口播稿一键做成竖屏短视频发布到 TikTok/YouTube
- 把播客或直播录像切成独立成片的 reels
- 越南语卖家生成带配音的商品介绍视频
- 让 Claude Code/Codex 等 agent 通过 MCP 批量生产视频

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L12:  LumReels turns a piece of text into a video in one of 160+ styles: the AI codes a brand-new animated scene for you
> L53: |🤖 **Built for AI agents**|MCP server, CLI and REST. Claude, Codex or any agent can create a video, submit a scene,
> L22: - **Local AI models if you want them.** Ollama or LM Studio can write the scenes instead of a paid API, alongside C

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `898371a8303a` · [字段定义](../../DATASET.md)*
