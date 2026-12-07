# h9-tec/arabic-ai-atlas

⭐ 52 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态地图与清单，可装成 agent 技能**

以 YAML 数据为唯一人工编辑源的阿拉伯语 AI 生态编目仓库：收录按国家组织的 LLM、ASR、TTS、OCR、Embedding、数据集、工具、基准与论文条目，并提供交互式地图（按方言/许可筛选）、国家×类型网格视图。仓库本身是一个 Claude Code 插件，含 5 个技能与离线读取 atlas 的 MCP server（recommend、lineage 等工具）。CI 按 schema 校验 PR，夜间任务拉取 Hugging Face 下载数据并重新生成地图与 dist 文件。运行需 uv。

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

- 按国家组织的条目统计（LLM/ASR/TTS/OCR/Embedding/数据集等类型）
- 可作为 Claude Code 插件安装，含 5 个技能与 MCP server
- MCP 工具 recommend 支持从 atlas 离线回答推荐问题
- CI 按 schema.json 校验 PR，夜间任务拉取 HF 下载数据重新生成产物

## 适用场景

- 按国家/方言/许可筛选阿拉伯语模型与数据集
- 让 agent 通过 MCP 工具查询阿拉伯语 TTS/ASR 等推荐
- 查找某类阿拉伯语 NLP 资源（如 OCR、Embedding）的条目与下载量

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.
> L44: |Country|Entries|LLM|ASR|TTS|OCR|Embedding|Datasets|Tools|Benchmarks|Papers|Orgs|

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-07"]
    y-axis "stars" 40 --> 53
    line [41, 44, 45, 46, 49, 51, 52, 52]
```

2026-11-07 41 → 2026-12-07 52（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `32bc65d28a41` · [字段定义](../../DATASET.md)*
