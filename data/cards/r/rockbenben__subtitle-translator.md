# rockbenben/subtitle-translator

⭐ 1,236 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rockbenben/subtitle-translator) · [官网](https://tools.newzone.top/en/subtitle-translator) · 个人维护 · 中文 README

**面向字幕用户：整季批量翻译 srt/ass/vtt 等字幕，时轴保持不变**

一个字幕批量翻译工具，支持 .srt/.ass/.vtt/.sbv/.lrc 六种格式，双语输出，130+ 源/目标语言。核心机制是把时间轴等格式信息在本地剥离、仅将台词文本发送给翻译引擎，译文行按原时间戳回填，时轴不会被改写。提供浏览器版（本地运行、无需账号）与 Windows/macOS/Linux 桌面应用，另有 `yarn cli` 无头命令行，复用同一套引擎、解析器与缓存。接入 9 个传统机翻 API 与 28 个 LLM 提供商/网关，带逐行校对、术语表、断点续翻（IndexedDB 行级缓存）等功能。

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

- 时间轴本地剥离后重装回填，模型只接触台词文本
- 六种字幕格式双语输出，保留 ASS 样式与 VTT 块结构
- 28 个 LLM 提供商/网关加 9 个机翻 API，GTX/Edge 免配置默认
- 行级缓存支持中断续翻，CLI 与 Web 共享配置导出 JSON

## 适用场景

- 一次导入整季剧集字幕批量翻译
- 生成上下双语的双语字幕并自定义 ASS 样式
- 用 CLI 在终端无头跑批量翻译任务
- 为多目标语言一次产出多个译文字幕文件

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: Paste a subtitle file into a general-purpose translator and two things go wrong: the model rewrites your timecodes,
> L41: - **Timing never reaches the model** — timecodes, cue numbers, ASS headers and VTT cue IDs are stripped locally and
> L66: Nine traditional machine-translation APIs, plus 28 LLM providers and gateways. GTX and Edge need no configuration a

## 星数曲线

```mermaid
xychart-beta
    title "rockbenben/subtitle-translator 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1204 --> 1236
    line [1206, 1209, 1212, 1214, 1215, 1217, 1219, 1221, 1222, 1223, 1225, 1226, 1227, 1228, 1229, 1230, 1231, 1232, 1230, 1231, 1234, 1234]
```

2026-11-25 1,206 → 2026-12-24 1,234（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4a142e486442` · [字段定义](../../DATASET.md)*
