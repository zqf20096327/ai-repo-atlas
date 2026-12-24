# Lanerra/saga

⭐ 149 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Lanerra/saga) · 个人维护

**让小说作者用本地模型辅助规划与撰写章节故事的桌面/CLI 工具**

SAGA（Semantic And Graph-enhanced Authoring）为写作者提供基于本地模型的小说创作流程：从设定开始，生成并编辑章节计划，逐章起草、审阅、修订，支持追回某段情节变更、分支尝试不同结局，最终导出 Markdown。每本书使用独立的本地 Neo4j 图存储与可选嵌入检索；模型由用户自行在 Ollama、LM Studio、llama.cpp 或其他 OpenAI 兼容服务器上运行，SAGA 不下载权重。提供 Linux 安装脚本与 macOS 源码运行方式，另有命令行界面与离线样例故事。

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

- 逐章计划—起草—审阅—修订的工作流，支持段落级溯源与分支改写
- 每本书独立本地 Neo4j 图存储，可选 Ollama/OpenAI 兼容嵌入做语义检索
- 支持 Ollama、LM Studio、llama.cpp 等 OpenAI 兼容本地服务作为写作模型后端
- Linux 一键安装脚本自带 Java 与 Neo4j，无需 sudo；支持中日泰等无空格语言写作

## 适用场景

- 用本地模型逐章规划并撰写小说，审阅后再接受
- 回溯某个角色的情节变化并尝试不同结局
- 离线环境下将完成的书籍导出为 Markdown

## 场景标签

`AI 写作` `知识图谱` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L3: **Semantic And Graph-enhanced Authoring** helps you write fiction with a local
> L14: Have a writing model running in **Ollama, LM Studio, llama.cpp** or another
> L100: 4. **Approve and draft** locks the plan and writes the first chapter.

## 星数曲线

```mermaid
xychart-beta
    title "Lanerra/saga 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 112 --> 152
    line [115, 116, 137, 146, 149, 149]
```

2026-11-25 115 → 2026-12-24 149（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f0a69d876a72` · [字段定义](../../DATASET.md)*
