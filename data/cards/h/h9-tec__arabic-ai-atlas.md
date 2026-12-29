# h9-tec/arabic-ai-atlas

⭐ 57 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态地图与清单，可装进 agent 的技能库**

以 awesome-list、交互式地图和可安装技能三种形态编目阿拉伯语 AI 生态：按 18 个阿拉伯国家/国际分类组织 LLM、ASR、TTS、OCR、嵌入、数据集、工具、基准、论文与机构条目，数据以 data/ 下 YAML 为唯一手工维护源，CI 按 schema 校验 PR，每夜任务拉取 Hugging Face 下载数并重新生成地图、README 与 dist/atlas.json。仓库本身是 Claude Code 插件（5 个技能 + MCP server），支持任意 MCP 客户端通过 recommend/lineage 工具离线查询。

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

- 按国家×类型组织的生态条目表与可搜索交互地图
- YAML 数据源 + CI schema 校验 + 每夜自动重建流水线
- 作为 Claude Code 插件提供 5 个技能与离线 MCP server
- MCP 提供 recommend 与 lineage（base_model 家族树）工具

## 适用场景

- 按方言、许可证、国家筛选阿拉伯语模型与数据集
- 让 agent 通过 MCP 工具推荐可用的阿拉伯语 TTS/ASR 模型
- 追踪阿拉伯语 NLP 生态各条目的下载量与更新

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L36: - YAML in `data/` is the only hand-edited source.
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 51 --> 58
    line [52, 53, 54, 55, 57, 57]
```

2026-11-30 52 → 2026-12-29 57（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6125bc54e2fb` · [字段定义](../../DATASET.md)*
