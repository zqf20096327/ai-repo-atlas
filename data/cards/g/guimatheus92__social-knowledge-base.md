# guimatheus92/social-knowledge-base

⭐ 17 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/guimatheus92/social-knowledge-base) · 个人维护

**把创作者视频转为可检索知识库的下载+转录+RAG 应用**

面向个人用户的工具链：用 gallery-dl/yt-dlp 批量下载公开创作者账号的视频（含 Reels/Story/Highlights，凭浏览器 cookies 认证），再用 faster-whisper 在 GPU 上批量转录（无 GPU 自动回退 CPU），通过 MCP 提取帧与 OCR，由 Claude Code 逐视频生成 markdown 笔记，并生成主题综述与可检索索引。提供 Next.js Web 界面（双语 PT/EN）、CLI 脚本两种用法，下载与转录流程可断点续传，SQLite manifest 记录进度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- gallery-dl + cookies 下载整账号视频（含 Highlights），支持按链接下载单个视频
- faster-whisper medium 批量 GPU 转录，自动检测 GPU 并回退 CPU，可断点续传
- MCP 视频分析（转录+帧+OCR+时间线）驱动 Claude Code 生成结构化 markdown 笔记
- Next.js Web UI 管理下载/媒体库/笔记生成，PT/EN 双语界面

## 适用场景

- 把喜欢的创作者的短视频账号整理成可搜索的笔记库
- 为葡萄牙语等语言的视频批量转录并生成指定语言的笔记
- 删除视频文件但保留笔记，需要时再重新下载

## 场景标签

`知识库管理` `RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L6: Turns a creator's videos (Instagram today; **TikTok/YouTube in progress**) into a markdown knowledge base: an LLM **
> L8: > **Two engines make it work.** **gallery-dl** (with `yt-dlp` + `ffmpeg`) does the **downloading** — it's the librar
> L36: 4. **Overview + RAG** — `prompts/synthesize-overview.md` generates `notes/<profile>/OVERVIEW.md` by theme; `scripts

## 星数曲线

```mermaid
xychart-beta
    title "guimatheus92/social-knowledge-base 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-05", "2026-12-23", "2026-12-28"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-11-29 14 → 2026-12-28 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0e1b2db2cd2b` · [字段定义](../../DATASET.md)*
