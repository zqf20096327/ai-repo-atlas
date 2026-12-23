# Lanerra/saga

⭐ 149 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Lanerra/saga) · 个人维护

**用本地模型写小说的桌面/CLI 工具：计划、逐章审阅、图谱记忆**

Semantic And Graph-enhanced Authoring 是面向虚构写作的桌面与命令行系统：从设定（premise）生成计划，逐章撰写并审阅，支持回溯到段落改动点、改写结局、分支成新书并导出 Markdown。每本书维护独立的本地 Neo4j 图与可选嵌入检索，通过 Ollama、LM Studio、llama.cpp 或 OpenAI 兼容服务器调用本地模型，不下载模型权重。Linux 提供安装脚本（自动准备 Python、Java、Neo4j），macOS 经 Homebrew 与 uv 从源码运行，工作流检查点存于 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计划→逐章生成→审阅→接受的写作工作流，支持场景级改写与结局分支
- 每本书独立本地 Neo4j 图存储与可选嵌入语义搜索
- 支持 Ollama/LM Studio/llama.cpp 等 OpenAI 兼容本地服务器，不下载模型权重
- Linux 一键安装脚本自带 SHA-256 校验，数据存放于 XDG 目录

## 适用场景

- 在本地模型上按章节计划创作小说并逐段审阅修改
- 追踪角色线索回到原文段落，尝试不同结局或分支新书
- 离线环境下用本地模型和知识图谱辅助写作

## 场景标签

`知识图谱` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Semantic And Graph-enhanced Authoring** helps you write fiction with a local
> L4: model. Start with a premise, shape the plan and review one chapter at a time.
> L14: Have a writing model running in **Ollama, LM Studio, llama.cpp** or another

## 星数曲线

```mermaid
xychart-beta
    title "Lanerra/saga 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 112 --> 152
    line [115, 116, 137, 146, 149]
```

2026-11-24 115 → 2026-12-23 149（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3582925418dd` · [字段定义](../../DATASET.md)*
