# h9-tec/arabic-ai-atlas

⭐ 53 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态图谱/清单，可装成 agent 技能**

以地图、表格与可安装技能三种形式组织的阿拉伯语 AI 生态目录：按国家收录 LLM、ASR、TTS、OCR、嵌入模型、数据集、工具、基准、论文与机构条目，标注许可证与下载量。数据以 data/ 下 YAML 为唯一手工编辑源，CI 按 schema 校验 PR，夜间任务拉取 Hugging Face 下载量并重新生成地图、README 与 dist 产物。仓库本身是 Claude Code 插件，含 5 个技能与离线读取图谱的 MCP 服务器，运行 MCP 服务器需 uv。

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

- 按国家×类型组织的生态地图与网格视图，条目标注许可证与下载量
- Claude Code 插件形式安装：5 个技能 + 离线 MCP 服务器（recommend/lineage 工具）
- YAML 单一数据源，CI 按 schema 校验，夜间任务自动拉取 HF 下载量并重建产物
- 通过 wanted.yaml 跟踪缺口条目，base_model 链接构建模型家族谱系

## 适用场景

- 为阿拉伯语 NLP 项目查找特定方言或许可证的开源模型
- 向 agent 提问'哪个开源阿拉伯语 TTS 能在手机上跑'并由图谱回答
- 按国家统计和比较阿拉伯语 AI 领域的资源分布

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L36: - YAML in `data/` is the only hand-edited source.
> L44: |Country|Entries|LLM|ASR|TTS|OCR|Embedding|Datasets|Tools|Benchmarks|Papers|Orgs|

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-14", "2026-12-16"]
    y-axis "stars" 44 --> 54
    line [45, 46, 49, 51, 52, 53, 53]
```

2026-11-17 45 → 2026-12-16 53（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3ac55b97fe58` · [字段定义](../../DATASET.md)*
