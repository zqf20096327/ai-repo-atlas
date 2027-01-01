# NPC-Worldwide/npcpy

⭐ 1,540 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**多模态 LLM、Agent 与知识图谱研发的 Python 库**

npcpy 为多模态语言模型、代理式 AI 与知识图谱的研发提供基础原语：NPC/Agent/ToolAgent/CodingAgent 类、NPCArray 多代理辩论与并行执行、基于 .npc/.jinx/team.ctx 文件的团队编排、MCP 服务器接入、知识图谱休眠/演化生命周期函数，以及返回类型化决策结果的 decision 模块。支持本地推理后端与云提供商，可经 Flask 提供服务。通过 pip 安装，面向构建 AI 应用与多代理系统的研究与开发人员。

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

- NPC/Agent/ToolAgent/CodingAgent 与多代理 Team/NPCArray 编排
- get_decision_response 返回 choice/noul/score 类型化答案与置信度
- 知识图谱 kg_initial/kg_evolve/kg_sleep/kg_dream 生命周期函数
- .npc/.jinx/team.ctx 文件格式与 MCP 服务器集成

## 适用场景

- 搭建多代理团队并用文件定义角色与工作流
- 在本地后端上快速试验类型化决策调用
- 接入 MCP 服务器为代理扩展外部工具
- 构建并演化知识图谱用于研究项目

## 场景标签

`Agent 框架` `多智能体` `知识图谱` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L131: ### Agent with tools

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1533 --> 1541
    line [1534, 1535, 1536, 1538, 1539, 1538, 1539, 1540]
```

2026-12-03 1,534 → 2027-01-01 1,540（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `615d825fce32` · [字段定义](../../DATASET.md)*
