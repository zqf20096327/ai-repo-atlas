# FujiwaraChoki/supoclip

⭐ 4,677 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/FujiwaraChoki/supoclip) · [官网](https://www.supoclip.com/) · 组织维护

**自托管的 AI 长视频切条工具，生成带字幕短视频**

自托管的 OpusClip 替代品：输入长视频（播客、演讲、直播 VOD），由模型从转录文本中挑选并打分片段，渲染为 9:16 竖版剪辑，含人脸居中裁切、词级同步字幕、钩子标题和可选 B-roll。转录支持 Whisper、AssemblyAI、Soniox；片段选择模型可本地 Ollama 或托管模型。部署方式含托管网页、iOS、桌面应用（alpha）、Docker Compose 自托管、MCP 服务器和 REST API。自托管对非商业用途与个人创作者免费，商业用途需书面许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从长视频自动挑选并按 hook/互动/价值/分享四维打分片段
- 词级同步字幕支持 Whisper、AssemblyAI、Soniox 三种转录源
- Docker Compose 一键自托管，同时提供 MCP 服务器与 REST API
- 直连 YouTube/TikTok/Instagram 发布，互动数据回流指导后续选片

## 适用场景

- 把播客和直播录像批量切成竖版短视频
- 在自己的服务器上处理视频而不上传到第三方平台
- 通过 MCP 客户端或 API 把切条流程接入自动化工作流

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L22: SupoClip is a self-hostable alternative to OpusClip: an open-source, AI-powered video clipping tool. Give it a long
> L53: - **AI highlights** — a local or hosted model picks highlights from the transcript. The limit scales with video len
> L57: - **Word-synced subtitles** — word-level timestamps from AssemblyAI, Soniox or Whisper, custom fonts, caption templ

## 星数曲线

```mermaid
xychart-beta
    title "FujiwaraChoki/supoclip 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4668 --> 4678
    line [4669, 4677, 4677]
```

2026-12-31 4,669 → 2027-01-02 4,677（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `406dbcd2fff2` · [字段定义](../../DATASET.md)*
