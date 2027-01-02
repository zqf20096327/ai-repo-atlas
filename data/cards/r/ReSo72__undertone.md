# ReSo72/undertone

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ReSo72/undertone) · [官网](https://eclipsemods.com/projects/undertone/) · 个人维护

**读你 liked 歌曲的歌词，按一句描述生成有序歌单**

本地运行的歌单编排工具：从 Spotify、YouTube Music、TIDAL、Apple Music、Last.fm 或本地文件夹导入喜欢的歌曲，抓取歌词后由用户自选的 AI 模型对每首歌做一次分析（语言、15 项情绪评分、主题、能量、一句话摘要），之后可用英文或阿拉伯文输入一句请求生成按情绪流排序的歌单，并推送回任一平台或导出 M3U8/CSV。提供本地 Web 应用（支持手机 PWA）、CLI 与 Claude Code skill 三种形态，要求 Python 3.10+，各平台需自建 OAuth 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每首歌一次 AI 分析：语言、15 项情绪评分、主题、能量与摘要
- 支持英文与阿拉伯文界面及查询，RTL 布局
- 跨平台歌曲匹配：ISRC 优先、去重合并、未匹配歌曲明确列出
- 全部在本机运行，带背景任务进度、停止与恢复

## 适用场景

- 用一句描述（如'关于想家的阿拉伯语和英语歌，约 30 首'）生成有序歌单
- 把多个平台喜欢的歌曲合并成一个可搜索、可按情绪过滤的曲库
- 在 Spotify、YouTube Music、TIDAL、Apple Music 之间迁移或重建歌单

## 场景标签

 · 领域:音乐/消费者工具

## 证据(README 行号)

> L26: Undertone reads the lyrics of the songs you love, in any language, and turns a plain request into an ordered playli
> L37: The same song liked in several places is counted once. Undertone then finds lyrics on public lyric sites (or in you
> L41: Everything runs on your own computer. It's a local web app that also works on your phone, a CLI, and a Claude Code 

## 星数曲线

```mermaid
xychart-beta
    title "ReSo72/undertone 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3d4ec78e9e70` · [字段定义](../../DATASET.md)*
