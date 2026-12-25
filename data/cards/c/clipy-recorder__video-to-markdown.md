# clipy-recorder/video-to-markdown

⭐ 836 · Shell · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/clipy-recorder/video-to-markdown) · [官网](https://arecformat.org) · 组织维护

**把视频转为 AI agent 可读的 Markdown（转录+关键时刻+截图）**

一个命令行包装器，内部调用开源 Clipy CLI（npx @clipy/cli context import），将 YouTube 链接、Loom 链接或本地视频文件转换为带时间戳转录、关键时刻与截图的 Markdown 文件，输出遵循开放的 AREC 1.4 规范（CC0）。YouTube/Loom 走机器上的字幕/转录抓取，本地视频在本机转录；默认无账号、无 API key、不上传。本地视频可接入 Ollama/LM Studio 等本地模型或自有 key 以从语音内容挑选关键时刻，无模型时以均匀间隔帧替代。需 Node.js 18.17+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 YouTube、Loom 链接与本地视频文件三种输入，输出 Markdown + 截图 bundle
- 本机处理，默认无账号、无 API key、不上传
- 输出遵循 AREC 1.4 开放规范，附 transcript.json 等结构化文件
- --json 输出路径供脚本调用，可自备 .vtt/.srt 字幕

## 适用场景

- 让 Claude Code/Cursor 等 agent 读取视频教程并按内容执行操作
- 把屏幕录像转成 bug 报告或文档素材
- 把带时间戳的转录文件交给 RAG 流程做检索

## 场景标签

`语音识别` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5:  Turn any video into Markdown your AI agent can read.
> L34: It is a small wrapper around the open-source Clipy CLI
> L128: |**Claude Code**|`video-to-markdown <video>`, then "read how-to.md and do what the video shows". Or install claude

## 星数曲线

```mermaid
xychart-beta
    title "clipy-recorder/video-to-markdown 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 919
    line [5, 13, 64, 87, 99, 445, 457, 462, 494, 524, 544, 720, 771, 790, 836]
```

2026-12-10 5 → 2026-12-25 836（+831）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `bf2ba73b3e02` · [字段定义](../../DATASET.md)*
