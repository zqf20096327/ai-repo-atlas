# rockbenben/subtitle-translator

⭐ 1,223 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/rockbenben/subtitle-translator) · [官网](https://tools.newzone.top/en/subtitle-translator) · 个人维护 · 中文 README

**给字幕译者/追剧用户：整季字幕批量翻译且不动时间轴**

浏览器端批量字幕翻译工具，支持 .srt/.ass/.vtt/.lrc 四种格式，本地剥离时间轴与 cue 编号后仅发送对白文本，接入 8 种传统翻译 API 与 27 个 LLM 提供商/网关，输出 120+ 语言，可一次翻译成多语言并分文件导出。默认使用免费 GTX/Edge API，全部处理在浏览器本地完成，字幕内容与 API key 不经过服务器；另提供基于同一引擎的 yarn cli 命令行，支持断点续译与双语字幕导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 时间轴与 cue 编号本地剥离，仅对白送翻，时轴不可被改动
- 批量上传整季文件，逐文件导出并汇总成功/失败统计
- 27 个 LLM 提供商/网关加 8 种传统 MT API，可多目标语言一次输出
- 双语字幕导出，双语 ASS 分离原文字幕样式，支持格式互转

## 适用场景

- 一次翻完整季剧集字幕并保留原时间轴
- 为追番/视频制作双语字幕并自定义样式
- 用 LLM 术语表保持整季人名与专有名词一致
- 批量翻译 Markdown 文档与 JSON 语言文件

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: Paste a subtitle file into a general-purpose translator and two things go wrong: the model rewrites your timecodes,
> L12: **Subtitle Translator** is a free, browser-based batch subtitle translation tool for `.srt`, `.ass`, `.vtt`, and `.

## 星数曲线

```mermaid
xychart-beta
    title "rockbenben/subtitle-translator 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1172 --> 1227
    line [1176, 1193, 1197, 1198, 1200, 1201, 1202, 1203, 1204, 1205, 1206, 1209, 1212, 1214, 1215, 1217, 1219, 1221, 1222, 1223, 1223]
```

2026-11-07 1,176 → 2026-12-07 1,223（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3823373dc503` · [字段定义](../../DATASET.md)*
