# h9-tec/arabic-ai-atlas

⭐ 54 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态图谱清单，可作为 agent 技能安装**

以 YAML 数据为单一来源维护的阿拉伯语 AI 资源目录：收录按国家组织的 LLM、ASR、TTS、OCR、嵌入模型、数据集、工具、基准与论文条目，CI 校验 PR，夜间任务拉取 Hugging Face 下载数并重新生成交互式地图与 dist 产物。仓库本身是 Claude Code 插件，含 5 个技能与一个离线读取图谱的 MCP server（recommend/lineage 等工具），也支持任意 MCP 客户端配置运行。许可证 MIT，运行需 uv。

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

- 按 18 个阿拉伯国家/国际分类的条目统计与国家×类型网格视图
- 作为 Claude Code 插件安装：5 个技能 + MCP server（recommend、lineage 工具）
- YAML 单一数据源 + schema 校验 + 夜间自动拉取 HF 下载量并重建产物
- 提供 dist/atlas.json 与 llms.txt 及可搜索、可过滤方言与许可的交互式地图

## 适用场景

- 为阿拉伯语项目查找可用的 TTS/ASR/OCR 模型与数据集
- 让 Claude 等 MCP 客户端通过 recommend 工具查询阿拉伯语模型选型
- 了解各阿拉伯国家 AI 模型与数据集的分布和许可情况

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.
> L36: - YAML in `data/` is the only hand-edited source.

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-14", "2026-12-18", "2026-12-23"]
    y-axis "stars" 48 --> 55
    line [49, 51, 52, 53, 54, 54]
```

2026-11-24 49 → 2026-12-23 54（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `17e3f98dd144` · [字段定义](../../DATASET.md)*
