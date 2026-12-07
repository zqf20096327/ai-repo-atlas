# NPC-Worldwide/npcpy

⭐ 1,536 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**面向开发者的多模态 LLM 与 Agent 研发 Python 库**

npcpy 为多模态语言模型、agentic AI 和知识图谱的研发提供基础原语。支持本地（llama.cpp、LM Studio、ollama、omlx）与云提供商调用；提供 NPC persona、Agent/ToolAgent/CodingAgent、NPCArray 多智能体辩论与团队编排、.npc/.jinx/team.ctx 文件格式、MCP server 集成、Flask 服务化、流式与 JSON/Pydantic 结构化输出、图像/音频/视频生成，以及带 sleep/dream 生命周期的知识图谱模块。通过 pip 安装，为 Python 库形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NPC Context-Agent-Tool 数据层，支持多智能体团队与编排
- 决策模块返回带概率的 typed answer（choice/noul/score）
- 通过 MCP server 与 .npc/.jinx 文件扩展 agent 能力
- 支持本地（llama.cpp/LM Studio/ollama/omlx）与云提供商

## 适用场景

- 构建多智能体团队自动化研究与开发任务
- 需要带置信度的分类/打分决策而非生成文本时调用决策模块
- 将本地或云端 LLM 统一接入同一套 agent 框架
- 为 agent 挂载自定义工具或 MCP 外部工具

## 场景标签

`Agent 框架` `多智能体` `知识图谱` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L131: ### Agent with tools

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1518 --> 1537
    line [1519, 1524, 1526, 1527, 1528, 1530, 1529, 1530, 1532, 1533, 1534, 1535, 1536, 1536]
```

2026-11-07 1,519 → 2026-12-07 1,536（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `469829a0b3dc` · [字段定义](../../DATASET.md)*
