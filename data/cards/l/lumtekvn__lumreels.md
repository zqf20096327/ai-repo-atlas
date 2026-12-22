# lumtekvn/lumreels

⭐ 973 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lumtekvn/lumreels) · [官网](https://reels.lumtek.net) · 组织维护 · 中文 README

**文字生成 9:16 竖屏视频：AI 编码场景并渲染带配音 MP4**

将一段文字转成竖屏视频：AI 根据风格描述编写全新的 HTML/SVG/WebGL 场景，检查自身预览帧后渲染 1080×1920 MP4，附带音乐、音效和英文/越南语配音。提供 160+ 种风格（每种为文本文件）、多风格批量生成、3 秒至 10 分钟时长支持、自备素材剪辑（Whisper 转写）、长视频切条与 B-roll 建议。面向内容创作者与 AI agent，通过 Web UI、CLI、REST 与 MCP 服务器操作；场景生成依赖 Anthropic key、Claude Code 或外部 agent 提交。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 为每段内容编写全新 HTML/SVG/WebGL 场景并自检预览帧
- 160+ 种风格，支持一次生成多至 12 个风格的视频
- 本地运行 Kokoro（英文）与 VieNeu（越南语）配音，edge-tts 作为回退
- MCP server、CLI 与 REST 接口供 Claude、Codex 等 agent 调用

## 适用场景

- 为无出镜的面授解说或广告批量生成竖屏短视频
- 把播客/直播长视频切条成多条 reels
- 给自己拍摄的视频自动剪辑、加字幕与配乐
- 让 AI agent 通过 MCP/REST 自动产视频并上传 Google Drive

## 场景标签

`视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11:  LumReels turns a piece of text into a vertical video in one of 160+ styles: the AI codes a brand-new animated scen
> L25: No stock footage and no drag-and-drop templates. The AI reads a written description of the style and **codes a bran
> L33: |🤖 **Built for AI agents**|MCP server, CLI and REST. Claude, Codex or any agent can create a video, submit a scene,

## 星数曲线

```mermaid
xychart-beta
    title "lumtekvn/lumreels 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 773 --> 991
    line [791, 821, 848, 900, 925, 948, 964, 973]
```

2026-12-14 791 → 2026-12-22 973（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `9bc309242296` · [字段定义](../../DATASET.md)*
