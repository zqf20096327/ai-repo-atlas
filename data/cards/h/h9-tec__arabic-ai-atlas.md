# h9-tec/arabic-ai-atlas

⭐ 57 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态的清单、交互地图与可安装 agent 技能**

收录阿拉伯语 AI 生态条目的聚合仓库，按 17 个阿拉伯国家/国际组织与 11 种类型（LLM、ASR、TTS、OCR、嵌入、数据集、工具、基准、论文、机构等）组织，条目含许可与 Hugging Face 下载量。仓库同时是一个 Claude Code 插件：包含 5 个 skills 与离线读取清单的 MCP 服务器，提供 recommend 与 lineage 工具供 agent 查询推荐。数据以 YAML 手工维护，CI 校验 schema，夜间任务拉取下载量并重新生成地图、README 与 dist 产物。安装需 PATH 中有 uv。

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

- 按国家×类型组织的条目矩阵（如 393 个 LLM、174 个 ASR、1163 个数据集）
- 可作为 Claude Code 插件安装：5 个 skills + MCP 服务器离线读取
- YAML 数据源 + schema 校验 CI + 夜间任务自动重建地图与 dist/atlas.json、llms.txt
- 交互地图支持搜索、按方言与许可筛选并分享过滤链接

## 适用场景

- 查找特定国家或方言的阿拉伯语模型/数据集
- 让 Claude 等agent 通过 MCP 工具回答阿拉伯语工具选型问题
- 跟踪阿拉伯语 NLP 资源的许可与下载量变化

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cc3fcfbd2ff2` · [字段定义](../../DATASET.md)*
