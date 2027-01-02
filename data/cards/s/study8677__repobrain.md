# study8677/repobrain

⭐ 1,395 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/study8677/repobrain) · [官网](https://github.com/study8677/repobrain/blob/main/docs/en/AGENT_CONTEXT.md) · 个人维护 · 中文 README

**为 AI 编码代理提供本地代码库知识层与溯源问答的引擎**

RepoBrain（前名 Antigravity Workspace Template）在项目内维护 .repobrain/ 知识层：rb-refresh 部署多 Agent 集群为每个模块生成知识文档，rb-ask 将问题路由到对应模块 Agent，回答附带文件路径与行号；rb-context 无需模型即可检索 HTTP/RPC/事件依赖。同一知识层被 Claude Code、Codex CLI 原生插件及 Cursor、Windsurf、Cline 等兼容环境共享。要求 Python 3.10+ 与至少一次提交的 Git 仓库，刷新前需干净工作树；首次构建大仓库需数分钟并消耗所配置模型的调用。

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

- 多 Agent 集群生成模块知识文档，rb-ask 按路由返回带文件路径与行号的回答
- rb-context 无需模型调用，单次查询跨多仓库检索 HTTP/RPC/事件依赖
- 一个 .repobrain/ 目录在多个 IDE/Agent 间共享，声明零厂商锁定
- 更新分阶段生效，失败时保留既有可用知识版本

## 适用场景

- 接手陌生仓库时带源码引用地提问架构与调用链
- 让 Claude Code/Codex 读取项目知识层而非全库 grep
- 修改函数前检查受影响的 HTTP/RPC/事件消费方
- 多 IDE 间切换时共享同一套项目约定与知识

## 场景标签

`多智能体` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: Cross-IDE repository knowledge engine for grounded codebase Q&A.
> L30: `rb-refresh` deploys a multi-agent cluster that autonomously reads your code — each module gets its own Agent that 
> L50: Architecture is **files + a live Q&A engine**, not plugins. Portable across any IDE, any LLM, zero vendor lock-in.

## 星数曲线

```mermaid
xychart-beta
    title "study8677/repobrain 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1358 --> 1398
    line [1362, 1361, 1363, 1364, 1365, 1368, 1373, 1376, 1377, 1379, 1381, 1382, 1385, 1387, 1389, 1390, 1393, 1395, 1395]
```

2026-12-03 1,362 → 2027-01-02 1,395（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8f91cfdd5eb5` · [字段定义](../../DATASET.md)*
