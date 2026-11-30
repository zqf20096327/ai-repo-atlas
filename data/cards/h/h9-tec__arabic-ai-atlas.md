# h9-tec/arabic-ai-atlas

⭐ 52 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态目录：地图+清单+可安装的 agent 技能**

以 YAML 数据为唯一人工编辑源，收录阿拉伯语 AI 生态条目并按国家（18 国/国际）与类型（LLM、ASR、TTS、OCR、嵌入、数据集、工具、基准、论文、组织）组织；CI 校验每个 PR，夜间任务拉取 Hugging Face 下载数并重生成地图、README 与 dist 产物。仓库本身打包为 Claude Code 插件：5 个技能加一个离线读取目录的 MCP 服务器，供 agent 通过 recommend/lineage 等工具查询；也支持任意 MCP 客户端配置接入。需 uv 在 PATH 上。MIT 许可。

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

- 按国家×类型组织的阿拉伯语 AI 条目目录（LLM 393、ASR 174、TTS 85、OCR 51、嵌入 66、数据集 1163 等）
- 打包为 Claude Code 插件：5 个技能 + 离线读取目录的 MCP 服务器（recommend/lineage 工具）
- 夜间任务自动拉取 HF 下载数并重生成地图与 dist/atlas.json、llms.txt
- YAML + schema.json 的 CI 校验贡献流程，含 wanted.yaml 缺口清单

## 适用场景

- 向 Claude 提问'哪些开源阿拉伯语 TTS 能在手机上运行'并得到目录依据的回答
- 检索某国/某方言/某许可证下的阿拉伯语模型、数据集与工具
- 以 MCP 客户端离线接入该目录做推荐查询

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.
> L44: |Country|Entries|LLM|ASR|TTS|OCR|Embedding|Datasets|Tools|Benchmarks|Papers|Orgs|

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 11 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 40 --> 53
    line [41, 42, 43, 41, 44, 45, 46, 49, 51, 52, 52]
```

2026-10-28 41 → 2026-11-30 52（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cb9edcbc031e` · [字段定义](../../DATASET.md)*
