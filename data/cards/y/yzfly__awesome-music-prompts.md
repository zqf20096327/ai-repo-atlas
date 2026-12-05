# yzfly/awesome-music-prompts

⭐ 53 · MIT · 推送 2026-11-14 · [GitHub](https://github.com/yzfly/awesome-music-prompts) · 个人维护 · 中文 README

**AI 音乐生成工具的提示词与写法示例合集**

面向 AI 音乐生成用户的提示词策展清单：区分两类提示范式——关键词堆叠式（Stable Audio/MusicFX/MusicGen/Riffusion 文本模式）与歌词+结构标签式（Suno/Udio），分别给出风格描述模板、[Verse]/[Chorus] 等段落标签用法与技巧清单，并收录 ChatGPT 辅助生成 Stable Audio 提示词的 GPT 模板。附工具/模型一览表与中英文双语版本，MIT 许可，欢迎社区补充条目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两类提示范式的区分与对应技巧（关键词堆叠 vs 歌词+结构标签）
- Suno/Udio 的段落结构标签（[Verse]/[Chorus]/[Bridge] 等）用法与注意事项
- 内嵌 StableAudioPromptGPT 提示词模板用于自动生成 Stable Audio 提示词
- 覆盖 Suno、ACE-Step、MusicGen、Stable Audio 等工具/模型一览表

## 适用场景

- 我写 Suno/Udio 歌词时查段落标签和风格框写法
- 给 Stable Audio 或 MusicGen 构造纯器乐的关键词堆叠提示词
- 了解当前有哪些文本生成音乐的工具与模型

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L8: Welcome to the **Awesome Music Prompts** repository! This is a curated collection of prompt examples and writing tec
> L34: ## Two Prompting Paradigms
> L41: ## Suno / Udio Prompting (Lyrics + Structure Tags + Style Tags)

## 星数曲线

```mermaid
xychart-beta
    title "yzfly/awesome-music-prompts 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-30", "2026-12-05"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-11-02 51 → 2026-12-05 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b2913bfd6dc5` · [字段定义](../../DATASET.md)*
