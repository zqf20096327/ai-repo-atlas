# h9-tec/arabic-ai-atlas

⭐ 55 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**为 agent 与研究者提供阿拉伯语 AI 生态目录、地图与可安装技能**

将阿拉伯语 AI 生态整理为交互地图、分类清单与可安装的 agent 技能三合一形态：按国家统计各类型条目（LLM 393、ASR 174、TTS 85、OCR 51、嵌入 66、数据集 1163 等），每条附组织、许可、下载量与 Hugging Face 链接。数据以 data/ 下的 YAML 为唯一人工编辑源，CI 校验 schema，夜间任务拉取下载数并重建地图与 dist 产物。仓库本身是 Claude Code 插件，含 5 个技能与一个离线读取目录的 MCP 服务器（recommend/lineage 工具），也可经 .mcp.json 接入任意 MCP 客户端，运行需 uv。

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

- 按国家×类型组织的条目清单（LLM/ASR/TTS/OCR/Embedding/数据集/基准/论文/工具/组织）
- 交互地图支持搜索、按方言或许可过滤、分享过滤链接
- 作为 Claude Code 插件分发：5 个技能 + 离线 MCP 服务器（recommend、lineage 工具）
- YAML 为唯一人工编辑源，CI 校验 schema，夜间任务更新下载数据

## 适用场景

- 给接入 MCP 的 agent 安装技能，让它回答阿拉伯语模型/ASR/TTS 选型问题
- 按国家或许可筛选可用的阿拉伯语模型与数据集
- 查找某方言（如 Darija、埃及方言）的语音识别或 TTS 资源

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.

## 星数曲线

```mermaid
xychart-beta
    title "h9-tec/arabic-ai-atlas 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-14", "2026-12-18", "2026-12-24"]
    y-axis "stars" 48 --> 55
    line [49, 51, 52, 53, 54, 54]
```

2026-11-25 49 → 2026-12-24 54（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `298a2056ee9a` · [字段定义](../../DATASET.md)*
