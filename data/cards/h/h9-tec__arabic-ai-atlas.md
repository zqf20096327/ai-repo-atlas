# h9-tec/arabic-ai-atlas

⭐ 57 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**为使用阿拉伯语 AI 资源的用户提供的生态地图与清单**

阿拉伯语 AI 生态的编目仓库：按国家组织 LLM、ASR、TTS、OCR、Embedding、数据集、工具、基准、论文与机构条目，提供交互地图、国家×类型网格视图，并随构建拉取 Hugging Face 下载量。仓库本身是 Claude Code 插件，含 5 个技能与一个离线读取图集的 MCP 服务器（recommend/lineage 工具）；数据以 data/ 下 YAML 为唯一人工编辑源，CI 按 schema 校验每个 PR，夜间任务重新生成地图与 README。MIT 许可，需 uv 在 PATH 上。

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

- 按 17 个国家/地区组织的条目统计（如 International 2200 条、沙特 355 条）
- 覆盖 LLM 393、ASR 174、TTS 85、OCR 51、Embedding 66、数据集 1163 等类型
- 以 Claude Code 插件分发：5 个技能 + MCP 服务器（recommend、lineage 工具）
- YAML 为唯一数据源，CI 校验 + 夜间任务拉取 HF 下载量并重建地图

## 适用场景

- 寻找支持特定阿拉伯方言或可在手机上运行的 TTS/ASR 模型
- 让 agent 通过 MCP 工具离线查询阿拉伯语 AI 资源
- 按许可协议筛选阿拉伯语数据集与模型
- 了解各阿拉伯国家在 AI 各类型上的条目分布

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
    x-axis ["2026-11-28", "2026-12-14", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 51 --> 58
    line [52, 53, 54, 55, 57, 57]
```

2026-11-28 52 → 2026-12-27 57（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9df9e7e6df68` · [字段定义](../../DATASET.md)*
