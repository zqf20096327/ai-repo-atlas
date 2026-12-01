# NPC-Worldwide/npcpy

⭐ 1,532 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/NPC-Worldwide/npcpy) · 组织维护

**构建多智能体与知识图谱应用的 Python 开发库**

npcpy 提供 NPC（人格）、Agent、ToolAgent、CodingAgent、Team 等原语，用于搭建多智能体应用，配套 NPC Context-Agent-Tool 数据层以文件化方式（.npc/.jinx/team.ctx）定义团队与工具，并通过 MCP 服务器接入外部工具。支持本地推理后端（llama.cpp、LM Studio、ollama、omlx）与云服务商调用，附 LLM 直调、类型化决策输出（choice/noul/score）、流式、JSON/Pydantic 结构化输出、图像音频视频生成、知识图谱休眠/做梦生命周期，及 Flask 服务化。定位为研究与开发用途的库，pip 安装。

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

- NPC/Agent/Team 抽象与 .npc/.jinx/.ctx 文件化团队定义
- 类型化决策模块返回 choice/noul/score 与概率置信度
- 支持 llama.cpp、LM Studio、ollama、omlx 本地后端与云服务商
- MCP 服务器集成与知识图谱 sleep/dream 生命周期

## 适用场景

- 搭建多智能体协作团队并编排任务
- 通过 ollama 本地模型做无 API key 的 LLM 调用与决策判定
- 为团队挂载自定义工具与 MCP 服务器扩展能力
- 用 Pydantic/JSON schema 获取结构化模型输出

## 场景标签

`多智能体` `知识图谱` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: `npcpy` is a library that provides key primitives for research and development with multimodal language models, age
> L132: The `Agent` class in `npcpy` comes with a set of default tools (sh, python, edit_file, web_search, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "NPC-Worldwide/npcpy 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-01"]
    y-axis "stars" 1518 --> 1533
    line [1521, 1522, 1523, 1519, 1524, 1526, 1527, 1528, 1530, 1529, 1530, 1532, 1532]
```

2026-10-29 1,521 → 2026-12-01 1,532（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `695b4e53210d` · [字段定义](../../DATASET.md)*
