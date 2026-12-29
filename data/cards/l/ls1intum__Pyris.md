# ls1intum/Pyris

⭐ 13 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ls1intum/Pyris) · [官网](https://ls1intum.github.io/Pyris/) · 组织维护

**连接 Artemis 学习平台与多种 LLM 的 REST 微服务**

Pyris 是 ls1intum 维护的中间层微服务，通过 REST API 将 Artemis 学习平台接入多种大语言模型，按任务调用不同处理管道。它为虚拟 AI 助教 Iris 提供能力：编程练习反馈（分析提交代码、构建日志）、基于 RAG 的课程内容讲解、自动生成课程能力项与交互式多选题。部署需按 Artemis 版本匹配对应 Pyris 版本；本地开发需 Python 3.13 与 Docker，使用 Poetry 管理依赖，模型通过 llm_config 配置文件声明，多数管道目前要求配置 GPT-4.1 系列模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向 Artemis/Iris 的任务化 LLM 管道 REST API
- RAG 支撑课程内容讲解，向量库使用 Weaviate
- 自动生成课程能力项与交互式多选题（MCQ）
- 能力系统按配置参数选择适合任务的模型

## 适用场景

- 为 Artemis 平台上的编程练习提供 AI 反馈
- 基于教师提供的学习材料回答课程内容问题
- 自动生成课程能力项与课堂互动测验

## 场景标签

`RAG` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Pyris is an intermediary system that connects the Artemis platform with various
> L4: Large Language Models (LLMs). It provides a REST API that allows Artemis to interact with different pipelines based 
> L7: Currently, Pyris powers Iris, a virtual AI tutor that assists students with

## 星数曲线

```mermaid
xychart-beta
    title "ls1intum/Pyris 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ab1f04ff5d43` · [字段定义](../../DATASET.md)*
