# rockbenben/subtitle-translator

⭐ 1,237 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/rockbenben/subtitle-translator) · [官网](https://tools.newzone.top/en/subtitle-translator) · 个人维护 · 中文 README

**字幕批量翻译工具：整季字幕一次译成 130+ 语言，保持时轴不变**

浏览器应用与桌面应用形式的字幕批量翻译工具：解析 SRT/ASS/SSA/VTT/SBV/LRC 六种格式，将时轴、序号与样式信息在本地剥离后送翻译引擎，译文再回插生成原格式或双语输出。支持整季批量、多目标语言、逐行审校、术语表、IndexedDB 缓存断点续译。提供 `yarn cli` 命令行使用同一引擎无头运行，并支持 Markdown 与 JSON 本地化文件输入。内置 GTX 与 Edge 免费引擎无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种字幕格式解析，双语输出与 ASS 样式预设（7 种）
- 时轴本地剥离再回插，不发送时间码到翻译引擎
- 27+ LLM 提供商与 9 种机器翻译引擎可选，含 OpenAI 兼容自定义端点
- 命令行与 Web 共用引擎、缓存与重试逻辑，支持断点续译

## 适用场景

- 把整季剧集字幕批量翻译成多种语言
- 生成原声+译文的双语字幕并自定义 ASS 样式
- 翻译动画歌词 LRC 文件并保持双语言同行
- 用术语表保持人名等术语在整季翻译中一致

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  Batch-translate subtitles into 130+ languages without touching the timing
> L41: - **Timing never reaches the model** — timecodes, cue numbers, ASS headers and VTT cue IDs are stripped locally and
> L68: - **Machine translation**: GTX, Edge, Google Translate, DeepL, DeepLX, Azure Translate, Qwen-MT, TranslateGemma and

## 星数曲线

```mermaid
xychart-beta
    title "rockbenben/subtitle-translator 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1210 --> 1239
    line [1212, 1214, 1215, 1217, 1219, 1221, 1222, 1223, 1225, 1226, 1227, 1228, 1229, 1230, 1231, 1232, 1230, 1231, 1234, 1236, 1237, 1237]
```

2026-11-28 1,212 → 2026-12-27 1,237（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4248e9d94c70` · [字段定义](../../DATASET.md)*
