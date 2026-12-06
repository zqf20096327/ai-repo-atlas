# h9-tec/arabic-ai-atlas

⭐ 52 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态图谱与清单，可作为 agent 技能安装**

以 YAML 数据为唯一人工维护源，收录阿拉伯语 AI 生态条目并按国家/类型组织：LLM、ASR、TTS、OCR、嵌入、数据集、工具、基准、论文、机构等，条目覆盖多个阿拉伯国家并统计 Hugging Face 下载量。仓库通过 CI 校验 PR、夜间任务重建交互式地图、README 与 dist 产物；本身打包为 Claude Code 插件（5 个技能 + 离线读取图谱的 MCP 服务器），供 agent 通过 recommend/lineage 工具查询。需要 PATH 中有 uv。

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

- 按 20 个阿拉伯国家/国际 × 条目类型组织的生态清单（LLM 393、ASR 174、TTS 85、OCR 51 等）
- 打包为 Claude Code 插件：5 个技能 + MCP 服务器（recommend、lineage 工具）离线读取图谱
- YAML 单一来源 + schema 校验 CI + 夜间任务拉取 HF 下载数据重建地图与产物
- 提供交互式地图，可按方言或许可过滤并分享过滤链接

## 适用场景

- 为 Claude 类 agent 安装技能以推荐阿拉伯语 TTS/ASR/LLM 等模型
- 查找某国家或某方言的阿拉伯语开源模型与数据集
- 了解阿拉伯语 NLP/语音生态的资源分布与许可证情况

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.
> L36: - YAML in `data/` is the only hand-edited source.

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-06"]
    y-axis "stars" 40 --> 53
    line [41, 44, 45, 46, 49, 51, 52, 52]
```

2026-11-06 41 → 2026-12-06 52（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c1bf2dc13bf3` · [字段定义](../../DATASET.md)*
