# h9-tec/arabic-ai-atlas

⭐ 54 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态编目：地图+清单+可安装的 agent 技能**

将阿拉伯语 AI 生态整理为三个形态：交互式地图（按国家与条目类型的气泡图，支持按方言/许可证筛选）、awesome 清单（LLM 393、ASR 174、TTS 85、OCR 51、嵌入 66、数据集 1163 等按国家统计）以及可安装到 agent 的技能包。数据源为 data/ 下手工维护的 YAML，CI 按 schema 校验 PR，夜间任务拉取 Hugging Face 下载量并重新生成地图与 dist 产物。仓库本身以 Claude Code 插件分发，含 5 个技能与一个离线读取 atlas 的 MCP 服务器（recommend/lineage 工具），也可配置给任意 MCP 客户端，运行需 uv。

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

- 按国家×条目类型组织的生态地图，支持按方言或许可证筛选与分享
- 5 个技能 + MCP 服务器（recommend/lineage 工具）离线读取 atlas
- YAML 为唯一手工数据源，CI schema 校验 + 夜间拉取 HF 下载量再生成产物
- base_model 链接构建模型家族谱系

## 适用场景

- 查找某个国家或方言的开源阿拉伯语 TTS/ASR/OCR 模型
- 在 Claude 中直接向 atlas 查询并获取推荐
- 为阿拉伯语 NLP 项目寻找数据集与嵌入模型

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.
> L44: |Country|Entries|LLM|ASR|TTS|OCR|Embedding|Datasets|Tools|Benchmarks|Papers|Orgs|

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-14", "2026-12-18"]
    y-axis "stars" 44 --> 55
    line [45, 46, 49, 51, 52, 53, 54]
```

2026-11-19 45 → 2026-12-18 54（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7dc155c8555f` · [字段定义](../../DATASET.md)*
