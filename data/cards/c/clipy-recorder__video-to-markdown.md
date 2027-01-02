# clipy-recorder/video-to-markdown

⭐ 1,216 · Shell · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/clipy-recorder/video-to-markdown) · [官网](https://clipy.online/youtube-to-agent-context) · 组织维护

**把视频转成带时间戳转录的 Markdown 供 AI agent 读取**

命令行工具：输入 YouTube 链接、Loom 链接或本地视频文件，输出 Markdown 文件及捆绑目录（逐段时间戳转录、关键时刻截图、transcript.json）。YouTube/Loom 取用字幕且不下载视频；视频文件在本机转录，默认离线语音模型，可配置 Ollama/LM Studio 等本地模型或自有 key 选取关键时刻。输出为 AREC 1.4 开放格式。依赖 Node.js 18.17+，通过 curl 脚本或 PowerShell 安装，无账号无 API key，默认数据不出本机。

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

- 支持 YouTube、Loom 链接与本地视频文件三种输入，输出结构化 Markdown 与转录
- 视频文件在本机转录，默认离线模型，无账号无上传
- 输出 AREC 1.4 开放格式，含时间戳、关键时刻截图与 agent 引用指令
- 可接 Ollama/LM Studio 本地模型或自有 key 做语义选段

## 适用场景

- 把无法看视频的 LLM 当作观众，喂入转换后的视频 Markdown
- 将屏幕录制转为 bug 报告或教程文档
- 为 RAG 流水线提供带时间戳的视频文本语料
- 让 Claude Code 等 agent 读取视频内容并执行其中步骤

## 场景标签

`编码 Agent` `RAG` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L5:  Turn any video into Markdown your AI agent can read.
> L26: Video is the one format AI agents still can't read. `video-to-markdown` turns it into a plain Markdown file
> L116: - **Video files** also get key moments with a screenshot each. Without a model, those are evenly spaced

## 星数曲线

```mermaid
xychart-beta
    title "clipy-recorder/video-to-markdown 星数(近 22 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1337
    line [5, 13, 64, 87, 99, 445, 457, 462, 494, 524, 544, 720, 771, 790, 836, 962, 1023, 1024, 1177, 1213, 1216, 1216]
```

2026-12-10 5 → 2027-01-02 1,216（+1,211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `90951aae1fcf` · [字段定义](../../DATASET.md)*
