# fortana-co/youtube-music-dl

⭐ 17 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/fortana-co/youtube-music-dl) · 个人维护

**给用户和 AI agent 用的 YouTube 音乐下载与打标 CLI**

基于 yt-dlp 的封装 CLI：下载 YouTube 单曲、播放列表和整专辑视频（按章节切分），自动写入标题/艺人/专辑/音轨号标签，清理歌名并按 `<artist>/<album>/NN - Title.ext` 命名，输出默认 Opus（可直接复制 YouTube 原生流），另支持 m4a 与 mp3。提供非交互 JSON stdout、稳定退出码契约、幂等重跑、`--probe` 预检和内置 agent skill，供 AI agent 直接驱动；含 retag 重打标命令。依赖 ffmpeg 与 JS 运行时（Deno/Node）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整专辑视频按 YouTube 章节或自定义 JSON/CSV 时间戳切分并逐曲打标
- Agent 友好设计：单行 JSON 输出、稳定退出码、幂等重跑、`--print-skill`/`--print-schema`
- 默认 Opus 直接复制原生流不重编码，支持 m4a/mp3
- retag 命令无需重新下载即可修正艺人/专辑标签并移动目录

## 适用场景

- 把 YouTube 上的整张专辑下载成按艺人/专辑归档、带完整标签的本地音乐库
- 用 Apple Music 等 Opus 不兼容场景时改用 m4a 输出
- 让 AI agent 通过自然语言指令代为下载和整理专辑
- 用 --probe 预检整专辑视频是否需要提供自定义章节文件

## 场景标签

 · 领域:媒体工具/音乐下载

## 证据(README 行号)

> L3: **youtube-music-dl** is an agent-friendly CLI tool that makes it super easy to download and label music from YouTube
> L7: It's a wrapper around the amazing yt-dlp. It can be used from the command line, in a script, or by an AI agent.
> L116: Because the CLI is non-interactive and emits stable JSON, an agent can drive it easily. E.g. "download this album 

## 星数曲线

```mermaid
xychart-beta
    title "fortana-co/youtube-music-dl 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7f7394d6b0d9` · [字段定义](../../DATASET.md)*
