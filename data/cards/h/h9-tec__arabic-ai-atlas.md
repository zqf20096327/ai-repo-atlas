# h9-tec/arabic-ai-atlas

⭐ 54 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**给 agent 用户安装的阿拉伯语 AI 生态地图与清单**

以 YAML 数据为唯一人工编辑源、CI 校验、夜间任务拉取 Hugging Face 下载量并重新生成地图与 README 的阿拉伯语 AI 资源编目仓库，覆盖 17 个阿拉伯国家的 LLM、ASR、TTS、OCR、嵌入、数据集、工具、基准与论文等条目，并提供交互式地图与筛选链接。仓库同时封装为 Claude Code 插件（5 个 skills + 离线读取 atlas 的 MCP server），agent 可通过 recommend/lineage 等 MCP 工具查询条目。许可证 MIT，插件安装需 PATH 中有 uv。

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

- 按国家 × 类型组织 17 个阿拉伯国家的 AI 条目（LLM/ASR/TTS/OCR/嵌入/数据集/工具/基准/论文/机构）
- 封装为 Claude Code 插件：5 skills + MCP server（recommend、lineage 工具，离线读取）
- 夜间任务拉取 Hugging Face 下载量并重新生成地图、atlas.json 与 llms.txt
- YAML 数据经 schema.json 的 CI 校验，wanted.yaml 跟踪缺口

## 适用场景

- 为阿拉伯语 NLP 项目查找特定国家的模型或数据集
- 在 Claude 中直接询问'哪个开源阿拉伯语 TTS 可在手机上运行'
- 按方言或许可证筛选浏览阿拉伯语 AI 生态地图

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L36: - YAML in `data/` is the only hand-edited source.
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 44 --> 55
    line [45, 46, 49, 51, 52, 53, 54, 54]
```

2026-11-20 45 → 2026-12-19 54（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9ec6ffffd9ba` · [字段定义](../../DATASET.md)*
