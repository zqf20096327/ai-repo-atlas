# rockbenben/subtitle-translator

⭐ 1,232 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/rockbenben/subtitle-translator) · [官网](https://tools.newzone.top/en/subtitle-translator) · 个人维护 · 中文 README

**字幕批量翻译工具：整季字幕一次译完且时轴不动**

面向有批量字幕翻译需求的用户，支持 .srt/.ass/.ssa/.vtt/.sbv/.lrc 六种格式，提供浏览器版、桌面版与 CLI 三种运行形态。关键机制是在本地剥离时间轴、逐行编号等结构信息，仅将台词文本发送给翻译引擎，译文回填后保持原时间轴；逐行缓存于 IndexedDB，中断后可续译。支持双语输出、术语表、逐行审校，以及 9 种传统机器翻译 API 和 28 个 LLM 提供商/网关；部分浏览器端被 CORS 拦截的提供商需经内置或自建中继。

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

- 本地剥离时间轴后再翻译，时间码不经模型、不被改写
- 整季批量处理，每集约 1 秒，逐行缓存可断点续译
- 六种字幕格式内容级识别，全部支持双语输出与 ASS 样式预设
- 同一引擎提供 CLI（yarn cli），并额外支持 Markdown 与 JSON locale 文件

## 适用场景

- 一次译完整季剧集字幕并保持时间轴不变
- 生成原文/译文双语字幕并自定义 ASS 样式
- 对整季字幕统一术语表保证译名一致
- 在终端批量跑翻译任务并断点续跑

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: Paste a subtitle file into a general-purpose translator and two things go wrong: the model rewrites your timecodes,
> L63: Nine traditional machine-translation APIs, plus 28 LLM providers and gateways. GTX and Edge need no configuration a
> L79: **Gateways**: OpenRouter, OpenCode Console, OpenCode Go, TokenHub (Tencent), Groq, Cerebras, SiliconFlow, Nvidia NI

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `577ad7de6e9e` · [字段定义](../../DATASET.md)*
