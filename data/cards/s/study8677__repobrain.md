# study8677/repobrain

⭐ 1,373 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/study8677/repobrain) · [官网](https://github.com/study8677/repobrain/blob/main/docs/en/AGENT_CONTEXT.md) · 个人维护 · 中文 README

**为 AI 编码代理提供跨 IDE 仓库知识层与代码问答**

RepoBrain 面向使用 AI 编码工具的开发者：rb-refresh 部署多 Agent 集群，按模块读取代码并生成知识文档，存放在项目内 .repobrain/ 目录；rb-ask 将问题路由到对应模块 Agent，返回带文件路径与行号的代码引用答案。支持 Claude Code、Codex CLI 原生插件，兼容 Cursor、Windsurf、VS Code + Copilot 等 IDE，提供 CLI、JSON 输出与可选 rb-mcp。模型后端可用登录式无头 CLI 或 OpenAI 兼容 API。首次构建大仓库需数分钟并消耗所配模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- rb-refresh 按模块生成知识文档，rb-ask 路由问题并返回带行号的代码引用
- .repobrain/ 知识目录跨 IDE 共享，支持任意 LLM 后端
- rb-context 可一次查询跨 Git 仓库的 HTTP、RPC 与事件依赖，查询无需调用模型
- 更新分阶段生效，失败时保留既有可用版本

## 适用场景

- 让 AI 编码代理回答代码库问题时有真实源码出处
- 排查一个接口在多个仓库中的调用方与事件依赖
- 新接手陌生代码库时快速了解模块架构与数据流向

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: Cross-IDE repository knowledge engine for grounded codebase Q&A.
> L30: `rb-refresh` deploys a multi-agent cluster that autonomously reads your code — each module gets its own Agent that 
> L125: |Compatible IDEs|Cursor, Windsurf, Gemini CLI, VS Code + Copilot, Cline, Aider, DeepSeek Harness|Shared context fi

## 星数曲线

```mermaid
xychart-beta
    title "study8677/repobrain 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1359 --> 1374
    line [1363, 1362, 1360, 1361, 1362, 1363, 1361, 1362, 1361, 1363, 1364, 1365, 1368, 1373]
```

2026-11-20 1,363 → 2026-12-19 1,373（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d28e7288a16c` · [字段定义](../../DATASET.md)*
