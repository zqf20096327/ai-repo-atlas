# ananthanarayanan431/llm-engineering-course

⭐ 129 · Python · Unlicense · 推送 2027-01-01 · [GitHub](https://github.com/ananthanarayanan431/llm-engineering-course) · 个人维护

**面向开发者的 LLM 工程分阶段实战课程（提示词到部署）**

以阶段编号组织的动手型 LLM 工程课程仓库，覆盖提示词、RAG、agents（LangGraph、MCP）、评测、微调与部署，每阶段含学习目标、项目顺序、检查清单与迷你项目。所有项目为可运行代码，通过 uv 一键管理 Python 3.11 与依赖，API key 统一放根目录 .env；项目分 root（共享环境）与 own（独立 pyproject，含离线测试）两类。建议 10–12 周、每周 6–8 小时的学习节奏，原 Jupyter notebook 已转为 .py 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按编号顺序的 8 个阶段，每阶段含 README、检查清单与迷你项目
- uv 一条命令完成 Python 3.11 与依赖安装，无需自行装 Python
- own 类项目通过 .env 中 LLM_MODEL 切换模型提供方
- 按阶段提供可选 extras（llamaindex/agents/eval/finetune/whisper 等）按需安装

## 适用场景

- 系统学习从提示词工程到 agent 部署的完整 LLM 开发流程
- 用可运行项目练习 RAG、评测与微调
- 在本地用免费模型（ollama:llama3.2）跑通课程示例

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # LLM Engineering Course
> L3: A hands-on, **step-by-step course** for building LLM applications: from your first prompt to RAG, agents, MCP, evalu
> L5: Work through the stages **in number order**. Each stage folder has its own README with learning goals, the project o

## 星数曲线

```mermaid
xychart-beta
    title "ananthanarayanan431/llm-engineering-course 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2027-01-02"]
    y-axis "stars" 127 --> 130
    line [128, 129, 129]
```

2026-12-21 128 → 2027-01-02 129（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `6f141d9e58c4` · [字段定义](../../DATASET.md)*
