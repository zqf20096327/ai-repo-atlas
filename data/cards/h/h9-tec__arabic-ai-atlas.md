# h9-tec/arabic-ai-atlas

⭐ 57 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/h9-tec/arabic-ai-atlas) · 组织维护

**阿拉伯语 AI 生态目录：地图+清单+可装 agent 技能**

以 YAML 数据为唯一人工编辑源、CI 校验 schema、夜间任务拉取 Hugging Face 下载量并重新生成地图与 README 的阿拉伯语 AI 生态聚合仓库。条目按国家与类型（LLM/ASR/TTS/OCR/嵌入/数据集/工具/基准/论文/组织）组织，覆盖 18 个国家/地区共数千条目。仓库本身是 Claude Code 插件：含 5 个 skills 与一个离线读取 atlas 的 MCP 服务器，可通过 recommend、lineage 等 MCP 工具查询。许可 MIT。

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

- 按国家×类型组织的条目矩阵（含国际、沙特、阿联酋、埃及等 18 地）
- 夜间任务拉取 Hugging Face 下载量并自动重建地图、README 与 dist 产物
- 以 Claude Code 插件分发：5 个 skills + 离线读取 atlas 的 MCP 服务器
- YAML+JSON schema 校验、wanted gaps 追踪与 base_model 家族树

## 适用场景

- 为阿拉伯语 NLP 项目查找特定国家/方言的模型与数据集
- 向 Claude 询问哪款开源阿拉伯语 TTS 可在手机上运行
- 按许可证或方言筛选浏览生态地图
- 为阿拉伯语生态补录缺失条目（wanted gaps）

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: **The Arabic AI ecosystem as a map, a list, and a skill your agent can install.**
> L36: - YAML in `data/` is the only hand-edited source.
> L40: - The repo is itself a Claude Code plugin: 5 skills + an MCP server that reads the atlas offline.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `20fabfba6971` · [字段定义](../../DATASET.md)*
