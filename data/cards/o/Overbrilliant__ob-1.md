# Overbrilliant/ob-1

⭐ 58 · TypeScript · Apache-2.0 · 推送 2026-11-18 · [GitHub](https://github.com/Overbrilliant/ob-1) · [官网](https://overbrilliant.com) · 组织维护

**免账号免 API key 的终端编程 agent CLI**

OB-1 是终端里运行的 CLI 编程 agent：读取代码库构建仓库地图，把独立子任务分发给隔离的只读子代理，对困难变更用 Fusion 在项目副本中生成 N 个候选并按真实检查筛选，默认最多三轮自我修正，检查不通过时上报而非假报成功。内置免费模型路由器，首条消息无需账号、API key 或银行卡；项目记忆存于 SQLite，可用 /memory 查看。通过 Homebrew、npm、原生安装包分发，Apache-2.0 许可。2026 年 11 月起进入维护模式，不再增加新功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置免费模型路由器，无需账号/API key 即可开始
- 并行只读子代理与 Fusion best-of-N 候选生成机制
- 自我修正循环禁止修改测试文件（test edit guard）
- SQLite 项目记忆与关系图可视化（/memory）

## 适用场景

- 在本地仓库中让 agent 自动完成编辑并通过项目检查
- 无 API key 环境下快速体验终端编程 agent
- 通过 MCP 服务器扩展 agent 可用工具
- 查看并管理 agent 在项目中积累的记忆图谱

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L40: OB-1 is a free, open-source CLI coding agent built around parallel work: it fans independent
> L48: The default path is free out of the box: OB-1 has an embedded free-models router built into the CLI
> L69:  Groq, Ollama, LM Studio, llama.cpp, vLLM, or a LAN GPU box.

## 星数曲线

```mermaid
xychart-beta
    title "Overbrilliant/ob-1 星数(近 21 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 27 --> 60
    line [29, 30, 31, 33, 36, 38, 39, 40, 43, 44, 45, 49, 50, 51, 50, 51, 53, 56, 57, 58, 58]
```

2026-11-10 29 → 2026-12-09 58（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `194cbee853d5` · [字段定义](../../DATASET.md)*
