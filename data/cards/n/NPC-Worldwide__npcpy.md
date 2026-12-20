# NPC-Worldwide/npcpy

⭐ 1,539 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**面向开发者的 Python 库：构建多模态 LLM、Agent 与知识图谱应用**

npcpy 提供 NPC（persona）、Agent、ToolAgent、CodingAgent、Team 等原语，用于构建多智能体应用；支持通过 .npc/.jinx/team.ctx 文件定义团队，集成 MCP 服务器获取外部工具，内置知识图谱生命周期（sleep/dream 处理）与类型化决策模块（choice/noul/score）。支持本地后端（llama.cpp、LM Studio、ollama、omlx）与云厂商，经 pip 安装，可用 Flask 服务化，支持流式、JSON/Pydantic 结构化输出及图像/音频/视频生成。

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

- NPC/Agent/Team 多智能体原语，团队可用 .npc/.jinx/.ctx 文件定义并直接执行
- MCP 服务器集成，NPC 自动获得外部工具
- 类型化决策模块：choice/noul/score 输出带置信度概率
- 知识图谱带 sleep/dream 生命周期处理函数

## 适用场景

- 用多个 persona 组建团队并行处理研究或分析任务
- 通过 ollama 本地模型免 API key 快速试验 LLM 调用与决策
- 为 agent 接入 MCP 外部工具（数据库、搜索、发布）
- 构建文本到图像/音频/视频的生成流程

## 场景标签

`多智能体` `Agent 框架` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L131: ### Agent with tools
> L322:  MCP server integration

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-20"]
    y-axis "stars" 1528 --> 1540
    line [1529, 1530, 1532, 1533, 1534, 1535, 1536, 1538, 1539, 1539]
```

2026-11-21 1,529 → 2026-12-20 1,539（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3534b7c31b57` · [字段定义](../../DATASET.md)*
