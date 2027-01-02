# hoodini/yuv-studio

⭐ 106 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/hoodini/yuv-studio) · [官网](https://yuv.ai) · 个人维护

**浏览器视频编辑器，AI agent 可经 128 个 MCP 工具实时驱动剪辑**

运行于本机 127.0.0.1 的浏览器视频编辑器，提供剪切、字幕（希伯来语+英语）、配音、竖屏重排、背景移除、模板、品牌套件与 MP4 导出等剪辑功能；同一套操作同时暴露为 REST API 与 128 个 MCP 工具，Claude Code、Codex、Cursor 等 agent 可实时驱动编辑器完成剪辑并逐项撤销。字幕可在本地用 faster-whisper 转写，或填入云端 key。本机运行的编辑器与全部 MCP 工具免费，AGPL-3.0，托管版另行收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 128 个 MCP 工具与 REST API 覆盖与编辑器界面相同的操作
- 本地 faster-whisper 转写生成希伯来语/英语逐词高亮字幕
- 自动剪除静音与填充词、竖屏人脸跟随重排、本机 GPU 背景移除
- 内置 AI 聊天可接 Claude/OpenAI/Groq 等 key 或本地 Ollama/LM Studio

## 适用场景

- 让 Claude Code/Codex 等 agent 按指令剪辑并导出短视频
- 为长视频自动生成 Reels/Shorts 切片与希伯来语字幕
- 长访谈的文字级剪辑：选中转写词句即剪切对应画面
- 多客户品牌套件下的批量短视频制作与发布排队

## 场景标签

`语音识别` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Edit in the browser on your own machine. Or tell Claude, Codex or Cursor what you want, and watch it cut, caption an
> L25: YUV.AI Studio makes **every edit an API call**. The same operations sit behind the editor, a REST API and 128 MCP t
> L28: - **Agent-native.** Not a chat bolted onto an editor: the editor *is* the API.

## 星数曲线

```mermaid
xychart-beta
    title "hoodini/yuv-studio 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 99
    line [5, 40, 56, 61, 71, 79, 81, 83, 84, 85, 86, 89, 90, 91, 91]
```

2026-12-04 5 → 2027-01-02 91（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7ef4340f0a04` · [字段定义](../../DATASET.md)*
