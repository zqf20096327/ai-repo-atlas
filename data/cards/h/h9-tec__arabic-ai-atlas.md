# h9-tec/arabic-ai-atlas

⭐ 57 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态目录：地图+清单+可安装的 agent 技能**

以地图、列表和可安装技能三种形态组织阿拉伯语 AI 生态：YAML 数据为唯一人工编辑源，CI 校验 schema，夜间任务拉取 Hugging Face 下载量并重新生成地图与 dist 文件。条目按国家×类型（LLM、ASR、TTS、OCR、嵌入、数据集、工具、基准、论文、组织）组织，覆盖 17 个国家/地区。仓库本身是 Claude Code 插件，含 5 个技能与一个可离线读取目录的 MCP 服务器（recommend、lineage 等工具），也支持任意 MCP 客户端。许可 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 17 个国家/地区统计条目的国家×类型矩阵
- Claude Code 插件形态：5 个技能 + 离线 MCP 服务器（recommend/lineage 工具）
- 夜间任务自动拉取 HF 下载量并重建地图、README 与 dist/atlas.json
- YAML 单一数据源 + CI schema 校验 + wanted gaps 跟踪

## 适用场景

- 为阿拉伯语项目查找特定方言或许可证的 TTS/ASR/OCR 模型
- 在 Claude 中直接询问'哪个开源阿拉伯语 TTS 能在手机上运行'
- 了解各阿拉伯国家的 LLM、数据集与组织分布

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.
> L44: |Country|Entries|LLM|ASR|TTS|OCR|Embedding|Datasets|Tools|Benchmarks|Papers|Orgs|

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-14", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 50 --> 58
    line [51, 52, 53, 54, 55, 57]
```

2026-11-27 51 → 2026-12-26 57（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0207d14778a7` · [字段定义](../../DATASET.md)*
