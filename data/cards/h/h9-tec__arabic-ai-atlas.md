# h9-tec/arabic-ai-atlas

⭐ 54 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态目录：地图+清单，可装为 agent 技能**

以 YAML 数据为唯一手工维护源，收录 18 个阿拉伯国家/国际来源的 LLM、ASR、TTS、OCR、嵌入模型、数据集、工具、基准、论文与机构条目；CI 按 schema 校验 PR，夜间任务拉取 Hugging Face 下载量并重新生成交互地图、README、atlas.json 与 llms.txt。仓库本身打包为 Claude Code 插件（5 个技能 + MCP 服务器），MCP 的 recommend 与 lineage 工具可离线读取目录并回答推荐、血缘类问题。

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

- 按国家与条目类型组织的目录，含国家分布表（LLM/ASR/TTS/OCR/Embedding/数据集等）
- 打包为 Claude Code 插件：5 个技能 + 离线读取目录的 MCP 服务器
- YAML 单一数据源 + schema 校验 CI + 夜间任务自动更新地图与 dist 产物
- MCP 提供 recommend 与 lineage（基于 base_model 家族树）工具

## 适用场景

- 为阿拉伯语项目查找可用的开源 TTS/ASR/OCR 模型
- 让 agent 通过 MCP 工具从目录回答模型推荐问题
- 按方言或许可证筛选浏览阿拉伯语 AI 生态地图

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
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-14", "2026-12-18", "2026-12-20"]
    y-axis "stars" 44 --> 55
    line [45, 46, 49, 51, 52, 53, 54, 54]
```

2026-11-21 45 → 2026-12-20 54（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8f6c622c8e2d` · [字段定义](../../DATASET.md)*
