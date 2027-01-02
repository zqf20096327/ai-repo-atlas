# chethanyadav456/Oppwire

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/chethanyadav456/Oppwire) · [官网](https://oppwire.xyz) · 个人维护

**自托管桌面应用：把社交 feed 过滤成机会与活动清单**

通过 Chrome 扩展读取 Instagram、LinkedIn、X、YouTube 的滚动内容，配合抓取 Devfolio、Unstop、Luma 公开列表，由本地 FastAPI+SQLite 后端分类为机会/活动/概念/新闻/噪音并给出 1-5 优先级。核心分类依赖本地多语言嵌入模型（约 120 MB）加关键词规则，并从用户保留/忽略操作中学习；图片文字用 Tesseract 或 AI 提供方读取，视频用字幕或本地 faster-whisper 转录。仅提示，不做自动操作；托管 AI 提供方默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Chrome 扩展离线队列读取四个社交平台的滚动内容，配对码绑定本地后端
- 本地嵌入模型分类器按用户纠正学习，无需云依赖
- 支持 Claude Code CLI、Anthropic、Gemini、OpenRouter、OpenAI 兼容 API 或 Ollama 作为可选 AI 提供方，API key 存 OS keychain
- 提供 Today、Feed、Calendar、Sources 等界面的 Tauri 桌面应用

## 适用场景

- 把分散在社交平台上的黑客松、活动与截止日期汇总到一个优先级清单
- 本地隐私环境下过滤 feed，不把内容发送到第三方服务
- 跟踪 Devfolio/Unstop/Luma 上的公开机会列表

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L18: Oppwire is a self-hosted desktop app that reads your social feeds and public opportunity sites, then turns them int
> L42: - Local backend (FastAPI + SQLite) that ingests posts and public listings from Devfolio, Unstop and Luma, then clas
> L46: - Optional AI providers: Claude Code CLI, Anthropic, Gemini, OpenRouter, any OpenAI-compatible API or Ollama. Off b

## 星数曲线

```mermaid
xychart-beta
    title "chethanyadav456/Oppwire 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 8 --> 18
    line [9, 10, 11, 12, 16, 17, 17]
```

2026-12-16 9 → 2027-01-02 17（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `73e6bc886f91` · [字段定义](../../DATASET.md)*
