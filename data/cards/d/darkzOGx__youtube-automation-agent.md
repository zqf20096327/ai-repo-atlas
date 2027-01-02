# darkzOGx/youtube-automation-agent

⭐ 5,938 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/darkzOGx/youtube-automation-agent) · [官网](https://github.com/darkzOGx/youtube-automation-agent#readme) · 个人维护

**自托管 AI 视频生成器：从主题/文章生成带配音的 YouTube 视频**

自托管的 YouTube 内容自动化工具，Node.js 编写，将一个主题、文章或 GitHub 仓库转写为带旁白的横版视频与竖版 Shorts，包含字幕、缩略图和 YouTube SEO 元数据。工作流为生成脚本→人工审阅修改→逐场景修复→渲染→定时上传，可依据留存数据复盘。文本、语音、图像提供方可选本地（Ollama、Kokoro/Piper）或托管服务；本地渲染依赖 Sharp 与 FFmpeg。提供 Dashboard、CLI 与 MCP server 三种入口，默认开启人工审批。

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

- 从主题、URL 或 GitHub 仓库生成脚本、配音、字幕、缩略图与 SEO 元数据
- 脚本生成后可暂停审阅，逐场景替换视觉、重生成旁白
- 支持本地全离线生产：Ollama 文本 + Kokoro/Piper 语音 + 本地幻灯片渲染，无需 API key
- 提供 Dashboard、CLI 与 MCP server 三种使用方式

## 适用场景

- 无需出镜地批量制作解说类 YouTube 视频与 Shorts
- 将已有文章或仓库转为带旁白的视频内容
- 用本地模型在无 API key 的环境下渲染视频
- 通过 MCP 在 agent 客户端中查询与创建视频任务

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: **Turn a topic, article or GitHub repository into a narrated YouTube video and vertical Shorts.** This self-hosted A
> L65: |Run on your own hardware|Ollama or an OpenAI-compatible server for scripts, Kokoro or Piper for voice, and local s

## 星数曲线

```mermaid
xychart-beta
    title "darkzOGx/youtube-automation-agent 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5738 --> 5956
    line [5756, 5777, 5801, 5812, 5826, 5841, 5860, 5925, 5938, 5938]
```

2026-12-21 5,756 → 2027-01-02 5,938（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `860b553e7cc4` · [字段定义](../../DATASET.md)*
