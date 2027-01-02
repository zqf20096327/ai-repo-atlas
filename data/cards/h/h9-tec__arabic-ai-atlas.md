# h9-tec/arabic-ai-atlas

⭐ 57 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 个人维护

**阿拉伯语 AI 生态图谱：地图+清单+可安装的 agent 技能**

将阿拉伯语 AI 生态整理为按国家组织的条目集，覆盖 LLM、ASR、TTS、OCR、Embedding、数据集、工具、基准、论文与机构，条目含许可证与 Hugging Face 下载量。数据源为 data/ 下手工维护的 YAML，CI 按 schema 校验 PR，夜间任务拉取下载量并重新生成地图、README、atlas.json 与 llms.txt。仓库同时打包为 Claude Code 插件（5 个 skills + MCP server），agent 可离线读取图谱并通过 recommend/lineage 等 MCP 工具查询。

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

- 按国家×类型组织的阿拉伯语 AI 条目集（含 1163 个数据集、393 个 LLM、174 个 ASR 等）
- 以 Claude Code 插件分发：5 个 skills + 可离线读取图谱的 MCP server
- YAML 为唯一人工编辑源，CI 按 schema 校验并夜间重建地图与分发文件
- MCP 工具支持 recommend 推荐与基于 base_model 链接的 lineage 谱系查询

## 适用场景

- 让 agent 回答“哪个开源阿拉伯语 TTS 能在手机上跑”这类生态选型问题
- 按方言、国家或许可证筛选阿拉伯语模型与数据集
- 查看各国阿拉伯语 AI 资源的分布与下载量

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
    x-axis ["2026-12-04", "2026-12-14", "2026-12-18", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 51 --> 58
    line [52, 53, 54, 55, 57, 57]
```

2026-12-04 52 → 2027-01-02 57（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f266f62ba0be` · [字段定义](../../DATASET.md)*
