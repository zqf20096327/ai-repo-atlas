# ananthanarayanan431/llm-engineering-course

⭐ 129 · Python · Unlicense · 推送 2026-12-21 · [GitHub](https://github.com/ananthanarayanan431/llm-engineering-course) · 个人维护

**面向学习者的 LLM 应用开发分阶段实战课程**

按编号顺序组织的分阶段课程仓库，覆盖提示词、RAG、Agent（LangGraph、MCP）、评估、微调到部署与 Capstone 项目。每个项目提供可运行代码，统一用 uv 管理 Python 与依赖，API key 集中放在根目录 .env。项目分 root（共享根环境，LangChain 0.3）与 own（独立 pyproject.toml，LangChain 1.x/LangGraph，带离线测试）两类；GPU 相关脚本标注为面向 Google Colab 编写。建议学习节奏约 10–12 周，每周 6–8 小时。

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

- 按编号顺序的 01–08 阶段目录，每阶段含 README、检查清单与 mini-project
- uv 一键管理环境，root/own 两类项目支持不同依赖组合（extras）
- 模型提供方可通过 LLM_MODEL 环境变量切换，含免费本地模型选项
- 所有 Jupyter notebook 已转为同名纯 .py 脚本

## 适用场景

- 系统学习从提示词到 Agent、部署的 LLM 应用开发
- 通过可运行项目练习 RAG 问答与文档摘要应用
- 按阶段自学并自测每个知识点的掌握情况

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A hands-on, **step-by-step course** for building LLM applications: from your first prompt to RAG, agents, MCP, evalu
> L5: Work through the stages **in number order**. Each stage folder has its own README with learning goals, the project o

## 星数曲线

```mermaid
xychart-beta
    title "ananthanarayanan431/llm-engineering-course 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 127 --> 130
    line [128, 129, 129]
```

2026-12-21 128 → 2026-12-24 129（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e534ffb9f717` · [字段定义](../../DATASET.md)*
