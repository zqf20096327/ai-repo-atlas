# NPC-Worldwide/npcpy

⭐ 1,539 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**面向开发者的多模态 LLM、Agent 与知识图谱 Python 开发库**

npcpy 提供多模态语言模型、agentic AI 与知识图谱研发所需的原始构件：NPC 人设对象、Agent/ToolAgent/CodingAgent、多智能体团队（NPCArray、Team）与 .npc/.jinx/team.ctx 文件格式，支持 MCP 服务器接入外部工具，并内置知识图谱的 sleep/dream 生命周期处理。通过统一接口调用本地（llama.cpp、LM Studio、ollama、omlx）与云端多家 provider，提供流式输出、JSON/Pydantic 结构化输出及图像、音频、视频生成函数；以 pip 包发布，另含 Flask 服务启动方式。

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

- 统一 get_llm_response 接口覆盖本地与云端多家 provider
- NPC/Agent/ToolAgent/CodingAgent 与多智能体辩论（NPCArray）
- .npc/.jinx/team.ctx 文件定义团队，可直接执行并访问 ctx 变量
- MCP 服务器集成与知识图谱 sleep/dream 生命周期

## 适用场景

- 快速搭建带工具调用与自定义人设的多智能体应用
- 在本地 ollama 模型上运行 agent 而无需 API key
- 用 typed decision 接口获得可设阈值的分类/评分/是非判断
- 通过 MCP 为团队接入搜索、后端托管等外部工具

## 场景标签

`多智能体` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L131: ### Agent with tools
> L322:  MCP server integration

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1527 --> 1540
    line [1528, 1530, 1529, 1530, 1532, 1533, 1534, 1535, 1536, 1538, 1539, 1539]
```

2026-11-13 1,528 → 2026-12-12 1,539（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d4e4effead2b` · [字段定义](../../DATASET.md)*
