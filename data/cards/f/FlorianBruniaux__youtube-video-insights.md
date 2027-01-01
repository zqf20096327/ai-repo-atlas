# FlorianBruniaux/youtube-video-insights

⭐ 27 · Python · 推送 2026-12-01 · [GitHub](https://github.com/FlorianBruniaux/youtube-video-insights) · 个人维护

**本地优先的 YouTube 转录研究工具：采集、检索、人工把关式研究**

将 YouTube 频道转为本地累积研究系统：通过 yt-dlp 子进程采集 VTT 字幕与元数据，用 SQLite/FTS5 建立带时间戳的段落索引；研究流程以人工把关为核心——每轮先评估本地证据，不足时最多展示 10 个候选并等待逐 ID 批准后采集。提供 CLI、仅绑定 127.0.0.1 的本地 Web 应用，以及只读 MCP 服务器供 Claude Code/Codex 查询语料。不做音频转写，仅使用 YouTube 已有的字幕。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SQLite/FTS5 带时间戳段落检索，目录与搜索不需 LLM
- 人工把关式累积研究：候选采集需逐 ID 单独批准
- 只读 MCP 服务器提供 4 个语料/视频/段落查询工具
- 确定性导出 dossier.md 与 manifest.json，法语/英语双语界面

## 适用场景

- 对多个 YouTube 频道建可检索的本地字幕资料库
- 内容研究与竞品/编辑监测
- 把带出处的语料导出后供文章写作或 RAG 管道使用
- 在 Claude Code/Codex 中通过 MCP 查询已建索引

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: Turn YouTube into a cumulative, local-first research system. Acquire VTT
> L63: Analysis uses a local or cloud LLM. Catalog import, transcript indexing, and
> L160: - Insight and Shorts generation send at most 10,000 transcript characters per LLM call. The CLI reports `USED/TOTA

## 星数曲线

```mermaid
xychart-beta
    title "FlorianBruniaux/youtube-video-insights 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-12-03 25 → 2027-01-01 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `196f7e6a1aab` · [字段定义](../../DATASET.md)*
