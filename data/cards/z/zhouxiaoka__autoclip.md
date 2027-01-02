# zhouxiaoka/autoclip

⭐ 25,853 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/zhouxiaoka/autoclip) · [官网](https://autoclip.tv/) · 个人维护 · 中文 README

**面向创作者的本地优先 AI 视频剪辑工具，长视频自动出短视频**

开源桌面应用，将链接、本地视频或直播回放自动切分为适配抖音、小红书、TikTok、Reels、YouTube Shorts 等平台的短视频，生成字幕、封面、标题与发布文案，支持 9:16 智能重构图、翻译、100+ 字幕样式库与发布日历排期。本地优先，切割与渲染在本机运行；LLM 可自带 API key 或完全离线（Ollama/LM Studio + Whisper/SenseVoice）。另提供 CLI 与 MCP server（uvx autoclip-mcp）供 AI 编码代理调用，Docker 部署提供 Web UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键从链接/本地文件/直播回放生成带字幕、封面、文案的短视频
- 本地优先运行，支持 100% 离线（Ollama/LM Studio + Whisper/SenseVoice）
- 内置 MCP server，Claude Code、Cursor 等代理可经终端直接剪片
- 100+ 免费字幕样式库与 Style Cloner 样式克隆/移植

## 适用场景

- 把播客、访谈、课程长视频批量剪成短视频发布
- 为抖音/小红书/TikTok 等平台生成 9:16 竖版切片与字幕
- 通过 Claude Code 等 AI 代理在终端自动化剪辑流程
- 用发布日历排期多平台内容

## 场景标签

 · 领域:内容创作/视频工具

## 证据(README 行号)

> L7: **The open-source OpusClip alternative** — local-first AI clipping for **podcasts, interviews, and gaming streams** 
> L28: **Local-first by design:** cutting and rendering run directly on your computer with no upload queues and no monthly
> L201: Let AI coding agents clip videos directly from your terminal (`claude mcp add autoclip -- uvx autoclip-mcp`). Full

## 星数曲线

```mermaid
xychart-beta
    title "zhouxiaoka/autoclip 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20175 --> 26314
    line [20686, 21461, 22062, 22331, 22622, 23075, 23621, 23785, 23864, 23982, 24101, 24215, 24281, 24429, 24501, 24582, 24690, 24776, 24847, 24934, 24993, 25053, 25216, 25402, 25737, 25803, 25803]
```

2026-12-03 20,686 → 2027-01-02 25,803（+5,117）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `09f5701dde82` · [字段定义](../../DATASET.md)*
