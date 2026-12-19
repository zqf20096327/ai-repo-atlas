# rockbenben/subtitle-translator

⭐ 1,232 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/rockbenben/subtitle-translator) · [官网](https://tools.newzone.top/en/subtitle-translator) · 个人维护 · 中文 README

**给需要批量翻译字幕的用户：整季字幕一次译完且不动时轴**

网页与桌面端字幕批量翻译工具：将时间轴、序号、ASS 头等在本地剥离后仅把台词发给翻译引擎，译后回插，避免时轴被改写。支持 .srt/.ass/.ssa/.vtt/.sbv/.lrc 六种格式、130+ 源/目标语言与双语输出，可整季数百个文件一次投递，每行结果经 IndexedDB 缓存以支持断点续译。内置免费引擎（GTX/Edge）开箱即用，另接入 9 个传统机翻 API、28 个 LLM 提供方与网关；提供 `yarn cli` 命令行与本地历史对比、术语表、逐行校对。运行需 Node.js >= 24。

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

- 时轴本地剥离再回插，仅台词进模型
- 六种字幕格式解析，双语输出与 ASS 样式预设
- 整季批量处理，逐行缓存可断点续译
- 9 个机翻 API + 28 个 LLM 提供方/网关，含 OpenAI 兼容自定义端点

## 适用场景

- 一次翻译整季剧集字幕并保留原时间轴
- 生成原文/译文双语字幕并调整 ASS 样式
- 用术语表保证人名等术语在全季一致
- 命令行无头批量翻译 Markdown/JSON 与字幕文件

## 场景标签

 · 领域:翻译/字幕工具

## 证据(README 行号)

> L13: Paste a subtitle file into a general-purpose translator and two things go wrong: the model rewrites your timecodes,
> L61: Nine traditional machine-translation APIs, plus 28 LLM providers and gateways. GTX and Edge need no configuration a
> L75: **LLM providers**: DeepSeek, OpenAI, Claude, Gemini, Qwen, Kimi (Moonshot), Doubao (Volcengine), Xiaomi MiMo, Zhipu

## 星数曲线

```mermaid
xychart-beta
    title "rockbenben/subtitle-translator 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1201 --> 1234
    line [1203, 1204, 1205, 1206, 1209, 1212, 1214, 1215, 1217, 1219, 1221, 1222, 1223, 1225, 1226, 1227, 1228, 1229, 1230, 1231, 1232]
```

2026-11-20 1,203 → 2026-12-19 1,232（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `57d170d14759` · [字段定义](../../DATASET.md)*
