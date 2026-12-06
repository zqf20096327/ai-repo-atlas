# rockbenben/subtitle-translator

⭐ 1,223 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/rockbenben/subtitle-translator) · [官网](https://tools.newzone.top/en/subtitle-translator) · 个人维护 · 中文 README

**字幕批量翻译工具：整季一次译完且时轴不变**

基于浏览器的批量字幕翻译工具，支持 .srt/.ass/.vtt/.lrc 格式，可在本地抽取时间轴与 cue 编号、仅发送对白文本到翻译引擎，避免时轴被改写。支持一次批量上传整季文件、多目标语言一次导出、双语输出与格式互转，可接入 8 种传统翻译 API 与 27 个 LLM 提供商及网关。提供 CLI 以同一引擎无头运行，翻译结果缓存在本地 IndexedDB，字幕内容与 API key 不经过服务器。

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

- 本地剥离时轴与 cue 编号，仅对白文本送翻译引擎
- 整季批量上传，多目标语言一次翻译并分别导出
- 支持 8 种传统 MT API 与 27 个 LLM 提供商/网关
- CLI 与 Web 共用同一引擎、解析器与缓存，可断点续跑

## 适用场景

- 把整季剧集字幕一次性翻译成中文并保留时轴
- 为动画/技术演讲字幕生成双语 ASS 输出
- 通过 CLI 脚本化批量翻译并断点续跑
- 从字幕中提取纯文本供 AI 摘要或内容再利用

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: **Subtitle Translator** is a free, browser-based batch subtitle translation tool for `.srt`, `.ass`, `.vtt`, and `.
> L26: - **Structural Separation**: Timecodes, cue numbers, ASS headers, and VTT cue IDs are extracted locally — only dial
> L36: Supports **8 traditional MT APIs** and **27 LLM providers and gateways**:

## 星数曲线

```mermaid
xychart-beta
    title "rockbenben/subtitle-translator 星数(近 20 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1172 --> 1227
    line [1176, 1193, 1197, 1198, 1200, 1201, 1202, 1203, 1204, 1205, 1206, 1209, 1212, 1214, 1215, 1217, 1219, 1221, 1222, 1223]
```

2026-11-06 1,176 → 2026-12-06 1,223（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b89539ca66a7` · [字段定义](../../DATASET.md)*
