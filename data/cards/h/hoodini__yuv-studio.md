# hoodini/yuv-studio

⭐ 90 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/hoodini/yuv-studio) · [官网](https://yuv.ai) · 个人维护

**浏览器视频剪辑器，AI agent 可通过 114 个 MCP 工具实时驱动**

在浏览器本地运行的开源视频剪辑器，核心设计是把每项剪辑操作同时暴露为 REST API 与 114 个 MCP 工具，使 Claude Code、Codex、Cursor 等 agent 可实时操作时间线。功能覆盖剪切、按文本删词、静音移除、希伯来语/英语逐词高亮字幕、竖版重构、背景移除、配音、品牌套件与 MP4 导出。字幕可经 faster-whisper 本地转录或接云端 key。依赖 Node.js 22+、ffmpeg/ffprobe 与 Chrome/Edge；本机功能免费（AGPL-3.0），云托管版另行收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 114 个 MCP 工具与 REST API 暴露全部剪辑操作，agent 可实时驱动编辑器
- 希伯来语与英语字幕：本地 faster-whisper 转录、逐词高亮、9 种样式
- Shorts finder 与一键自动剪辑（Edit it for me）生成为可手动修改的普通项目
- 本机运行免费、素材不上传（127.0.0.1），AGPL-3.0 无水印无导出限制

## 适用场景

- 让 Claude Code/Cursor 通过 MCP 代我完成剪切、加字幕并导出
- 把长讲座自动切成带封面和文案的 Reels/Shorts 短片
- 本地离线给视频做希伯来语/英语逐词字幕并翻译成多语言
- 用品牌套件和客户风格批量为多个客户产出社媒视频

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L25: YUV.AI Studio makes **every edit an API call**. The same operations sit behind the editor, a REST API and 114 MCP t
> L28: - **Agent-native.** Not a chat bolted onto an editor: the editor *is* the API.
> L88: |🔌 **MCP + REST**|114 MCP tools and a REST API over the same operations. Claude Code, Claude Desktop, Codex, Cursor

## 星数曲线

```mermaid
xychart-beta
    title "hoodini/yuv-studio 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 0 --> 98
    line [5, 40, 56, 61, 71, 79, 81, 83, 84, 85, 86, 89, 90, 90]
```

2026-12-01 5 → 2026-12-30 90（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `2c995d50d0de` · [字段定义](../../DATASET.md)*
