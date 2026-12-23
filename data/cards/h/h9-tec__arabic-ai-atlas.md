# h9-tec/arabic-ai-atlas

⭐ 54 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态目录：地图+清单，可安装为 agent 技能**

按国家组织阿拉伯语 AI 生态的编目仓库：收录 LLM、语音识别、语音合成、OCR、嵌入、数据集、工具、基准与论文等条目（如 393 个 LLM、1163 个数据集），按 22 个阿拉伯国家与国际条目分类，并标注许可与 Hugging Face 下载量。数据以 YAML 手工维护，CI 按 schema 校验 PR，夜间任务拉取下载量并重新生成地图、README 与 dist 产物。仓库本身也是 Claude Code 插件：包含 5 个技能与一个离线读取 atlas 的 MCP 服务器，供 agent 通过 recommend/lineage 工具查询。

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

- 按国家×类型组织的条目地图与网格视图，标注许可与下载量
- YAML 为唯一手工数据源，CI 校验 PR，夜间任务重新生成产物
- 作为 Claude Code 插件分发：5 个技能 + 离线 MCP 服务器（recommend/lineage 工具）
- 支持任意 MCP 客户端通过 .mcp.json 接入

## 适用场景

- 查找某个阿拉伯国家或方言的开源 TTS/ASR/OCR 模型
- 为 agent 安装技能，用自然语言查询阿拉伯语 AI 资源
- 了解阿拉伯语 AI 生态在各国家的分布与许可状况

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: # Arabic AI Atlas
> L36: - YAML in `data/` is the only hand-edited source.
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-14", "2026-12-18", "2026-12-23"]
    y-axis "stars" 48 --> 55
    line [49, 51, 52, 53, 54, 54]
```

2026-11-24 49 → 2026-12-23 54（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2cfb710b1acd` · [字段定义](../../DATASET.md)*
