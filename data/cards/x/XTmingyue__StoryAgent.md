# XTmingyue/StoryAgent

⭐ 10 · Python · GPL-3.0 · 推送 2026-07-15 · [GitHub](https://github.com/XTmingyue/StoryAgent) · 个人维护 · 中文 README

**面向网文作者：一键拆解小说章节为节奏表与拆书 Excel**

Python CLI 工具，将长篇网文 TXT 拆解为结构化产物：逐章章纲、章节节奏、故事线、亮点，滚动归纳不超过 10 章的故事片段，并提炼整体主线、支线与叙事循环公式，导出 Markdown 与 Excel 拆书表。依赖 OpenAI 兼容接口的 LLM 服务（如 DeepSeek、智谱 GLM、Kimi），需配置 API key；支持并行拆解、断点续跑与分批处理，提供 run 一键流程与 split/extract/segments/outline/export 分步命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单章并行拆解：约 600 字章纲、节奏、故事线与亮点提取
- 滚动片段提取与整体大纲，提炼可复用的叙事循环公式
- 导出可二次编辑的 Excel 拆书表，支持 md↔xlsx 转换
- 断点续跑与分批拆书（extract --num）

## 适用场景

- 拆解完成的网文，复盘节奏与爽点设计
- 整理章节结构作为新小说构思参考
- 生成拆书表供人工校对编辑

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: StoryAgent 面向网文拆书场景：先逐章提取章纲、节奏、故事线和亮点，再从已完成的章节拆解中滚动归纳故事片段、整体大纲与叙事循环。拆解结果可用于研究节奏、复盘爽点设计，或作为后续新小说构思的参考资料。
> L51: - 支持 OpenAI 兼容接口的 LLM 服务，例如 DeepSeek、智谱 GLM、Kimi 等

## 星数曲线

```mermaid
xychart-beta
    title "XTmingyue/StoryAgent 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e008463c7a53` · [字段定义](../../DATASET.md)*
