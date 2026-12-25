# spanthetree/hikidashi

⭐ 4 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/spanthetree/hikidashi) · 个人维护

**自托管 Instagram 收藏归档库：本地模型检索所说所见**

导入 Instagram 数据导出后，为每条收藏的 Reel 保留副本，并用本地模型索引字幕、语音转录（faster-whisper）与屏幕文字（Tesseract），支持按关键词和语义搜索、从收藏内容回答问题并给出出处引用。Ollama 模型自动打标签与摘要，菜谱转为食材清单与步骤，地点汇集到地图，可导出至 Mealie、Tandoor、Paprika、Obsidian。以 Docker 部署为主，重处理阶段可放在带 GPU 的独立机器或改用托管 AI API。许可为 PolyForm Noncommercial，1.0 前处于活跃开发状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 字幕、转录与屏幕文字的按关键词和语义联合搜索
- 基于 Ollama 的本地自动分类、摘要与菜谱提取
- 重处理阶段可分离到 GPU 机器或切换托管 AI API
- 导出至 Mealie、Tandoor、Paprika 及 Obsidian vault

## 适用场景

- 在本地搜索自己收藏的 Reel 中说过、展示或屏幕上的内容
- 把收藏的菜谱整理成食材清单和购物清单
- 为自己的收藏库建立脱离 Instagram 的永久副本

## 场景标签

`语义搜索` `语音识别` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L17: Instagram's Saved tab can't find a reel by what it says or shows. Hikidashi
> L20: remember. It runs on your own machine, with local models.
> L38: - **Tags and summaries.** A local model (Ollama) files

## 星数曲线

```mermaid
xychart-beta
    title "spanthetree/hikidashi 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `70806b28b290` · [字段定义](../../DATASET.md)*
