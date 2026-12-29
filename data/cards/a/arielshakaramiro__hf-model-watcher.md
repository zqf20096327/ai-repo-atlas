# arielshakaramiro/hf-model-watcher

⭐ 13 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/arielshakaramiro/hf-model-watcher) · 个人维护

**每日自动收录 Hugging Face 新模型的目录：视觉/语音/印尼语 LLM**

一个由 GitHub Actions 每日自动更新的 Hugging Face Hub 新模型目录仓库：按 Vision、Speech、LLM Indonesia 三个类别查询 Hub API，经过名称噪声过滤与早期热度过滤（3 赞或 500 下载）后追加到 CSV 目录，生成按点赞排序的每日报告并自动提交；目录含 model_id、任务、参数量、许可证、base_model、语言等字段，可直接以 pandas 读取原始 CSV；分类与过滤阈值可在 config.json 中自定义。不含模型推理功能，仅供检索与追踪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 每日自动查询、过滤、追加 CSV 并自动提交
- 三个类别：Vision、Speech、印尼语 LLM（按语言标签 id 全量收录）
- CSV 目录含参数量/许可证/base_model/语言等结构化字段
- config.json 可自定义分类、热度阈值、时效与排除正则

## 适用场景

- 每日追踪 Hugging Face 上视觉、语音领域的新发布模型
- 全量跟踪印尼语 NLP 生态的新模型发布
- 用 pandas 读取 CSV 做模型生态的数据分析

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: A daily, self-updating catalog of new models on the Hugging Face Hub, in three categories:
> L9: Every morning a GitHub Actions workflow queries the Hub, filters out noise, adds newly found models to a CSV catalog
> L85: 2. **Filter.** A model is kept only if it was created in the last 30 days and its name doesn't look like a throwawa

## 星数曲线

```mermaid
xychart-beta
    title "arielshakaramiro/hf-model-watcher 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-14", "2026-12-17", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 14
    line [4, 6, 7, 4, 8, 11, 12, 13, 13]
```

2026-10-29 4 → 2026-12-29 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `be274c49ce22` · [字段定义](../../DATASET.md)*
