# h9-tec/arabic-ai-atlas

⭐ 54 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**给 agent 与阿拉伯语 AI 研究者用的阿拉伯 AI 生态目录**

以 YAML 数据为唯一手工维护来源的阿拉伯语 AI 生态目录，按国家组织 LLM、语音识别、TTS、OCR、嵌入、数据集、工具、基准、论文等条目，并标注许可与 Hugging Face 下载数。仓库提供交互式地图与国家×类型网格视图，通过 CI 校验 PR、夜间任务拉取下载数并重生成 README 与 dist 文件。仓库同时打包为 Claude Code 插件：5 个技能加一个离线读取目录的 MCP server（recommend/lineage 工具），运行需 uv。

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

- 按国家与条目类型组织的目录，覆盖 18 个阿拉伯国家/地区
- 打包为 Claude Code 插件：5 个技能 + 离线 MCP server（recommend、lineage 工具）
- CI 按 data/schema.json 校验 PR，夜间任务拉取 HF 下载数并重生成地图与 dist 产物
- 任意 MCP 客户端可通过 .mcp.json 接入

## 适用场景

- 为阿拉伯语项目查找可用的开源 TTS/ASR/OCR 模型
- 让 Claude 类 agent 通过 MCP 工具查询阿拉伯 AI 生态条目
- 了解各阿拉伯国家 AI 模型与数据集的分布与许可情况

## 场景标签

`精选清单` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L36: - YAML in `data/` is the only hand-edited source.
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-14", "2026-12-18", "2026-12-21"]
    y-axis "stars" 45 --> 55
    line [46, 49, 51, 52, 53, 54, 54]
```

2026-11-22 46 → 2026-12-21 54（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0f1f625eac53` · [字段定义](../../DATASET.md)*
