# VigoZhao/AI-Visual-Prompt-Cookbook

⭐ 942 · HTML · MIT · 推送 2026-12-01 · [GitHub](https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook) · [官网](https://prompts.vigocreativeai.com/site/) · 个人维护

**AI 图像生成的结构化风格 JSON 提示词库**

将视觉风格提炼为自包含的 style.json 提示词模板：含变量占位符、示例取值、风格保真锚点与负面提示词，用户替换变量后粘贴到 ChatGPT、Claude、Nano Banana Pro 等 LLM 图像工作流生成图片。收录 344 个风格，按照片涂鸦、拼贴、字体海报、旅行、编辑极简、产品广告六类组织，每个风格附 16:9 与 9:16 双预览图，按周更新风格，支持 Python 脚本校验 JSON 格式，README 提供多语言版本。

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

- 344 个 style.json 风格模板，含变量占位符与示例取值
- 结构化字段：风格保真锚点、避免复制内容、负面提示词
- 每个风格附横竖两版预览图与 Copy Prompt 库
- Python 脚本校验 JSON，README 提供六种语言版本

## 适用场景

- 为社交快照、海报、产品广告快速套用统一视觉风格
- 在不同图像模型间复用同一套风格提示词
- 按类别浏览查找字体海报、旅行拼贴等特定风格灵感

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Copy a JSON, get a style. Drop one <code>style.json</code> into ChatGPT, Claude, Nano Banana Pro, or any LLM image
> L19:  A curated library of plug-and-play visual prompt styles for AI image generation, distilled from visual design refe
> L102: Six visual systems to start with. Every style ships as one JSON plus two preview images. Browse the complete set o

## 星数曲线

```mermaid
xychart-beta
    title "VigoZhao/AI-Visual-Prompt-Cookbook 星数(近 25 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 791 --> 955
    line [823, 824, 804, 838, 840, 841, 843, 844, 846, 849, 853, 858, 860, 862, 869, 879, 888, 896, 902, 908, 916, 919, 925, 929, 942]
```

2026-10-31 823 → 2026-12-03 942（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d41fd1ce58f4` · [字段定义](../../DATASET.md)*
