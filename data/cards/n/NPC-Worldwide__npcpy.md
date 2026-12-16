# NPC-Worldwide/npcpy

⭐ 1,539 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**构建 LLM、多智能体与知识图谱应用的 Python 库**

npcpy 为多模态语言模型、智能体与知识图谱的研发提供基础原语：NPC 人格定义、Agent/ToolAgent/CodingAgent、多智能体团队与辩论（NPCArray）、JSON/Pydantic 结构化输出、图像/音频/视频生成，以及带 sleep/dream 生命周期的知识图谱。通过 NPC Context-Agent-Tool 数据层做上下文工程，支持本地（llama.cpp、LM Studio、ollama、omlx）与云端多家 provider，并可经 Flask 提供服务、接入 MCP server 获取外部工具。以 PyPI 包形式分发，pip 即可安装。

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

- 支持本地（llama.cpp/LM Studio/ollama/omlx）与云上多家 LLM provider 统一调用
- NPC/Agent/ToolAgent/CodingAgent 与多智能体团队、辩论（NPCArray）
- typed 决策模块返回 choice/yes-no/score 及置信度概率
- .npc/.jinx/team.ctx 文件格式定义团队，支持 MCP server 集成

## 适用场景

- 用 Python 快速搭建多智能体协作流水线
- 本地运行开源模型并接入自定义工具构建 agent
- 为文本分类/打分等任务获取带置信度的结构化决策结果
- 构建并演化领域知识图谱

## 场景标签

`多智能体` `知识图谱` `视频生成` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L131: ### Agent with tools
> L252: ### Multi-agent team

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16"]
    y-axis "stars" 1528 --> 1540
    line [1530, 1529, 1530, 1532, 1533, 1534, 1535, 1536, 1538, 1539, 1539]
```

2026-11-17 1,530 → 2026-12-16 1,539（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `60243b7cdfea` · [字段定义](../../DATASET.md)*
