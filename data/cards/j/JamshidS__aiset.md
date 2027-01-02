# JamshidS/aiset

⭐ 19 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/JamshidS/aiset) · [官网](https://pypi.org/project/aiset-cli/) · 个人维护

**把代码仓库组织成 Claude Code 智能体团队的开发工具**

一个 CLI 工具（PyPI 包 aiset-cli）：扫描仓库或 monorepo 后，通过 aiset-init 生成 PM、每仓库/技术栈一名工程师、QA 与集成检查器的 Claude Code 子代理团队，并写入 .claude/ 目录。工作区记忆以纯 Markdown/JSON 文件保存知识简报、笔记与任务记录，跨会话保留；本地仪表盘（127.0.0.1）实时显示各代理的读取文件、模型与 token 成本。需 Python 3.9+、Git 与 Claude Code；零运行时依赖，仅用 Python 标准库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- aiset-init 生成 PM+工程师+QA 团队及持久化工作区记忆（briefs/notes/episodes）
- teammap 命令提供端点→处理函数→前端调用、变更影响与测试失败分组等代码检索
- 本地仪表盘实时显示每个代理的任务、模型、token 与成本，架构图可导出 Mermaid
- 零运行时依赖，仪表盘仅绑定 127.0.0.1，不读取 .env 与 secrets

## 适用场景

- 多个仓库并行开发时让代理团队分工协作并共享记忆
- 让 AI 代理按 GitHub issue 工作并生成草稿 PR
- 为大型 monorepo 生成可追溯的架构图与代码地图

## 场景标签

`多智能体` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Turn your repositories into a team of Claude Code agents that remember what they learn,
> L41:  Needs Python 3.9+, Git and Claude Code; TypeScript indexing also uses Node.js. Works with a folder of repositories
> L190: aiset is built on them. `aiset-init` writes the subagent files for you, one per repo or stack, with each agent's r

## 星数曲线

```mermaid
xychart-beta
    title "JamshidS/aiset 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-12-04 16 → 2027-01-02 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `00b807304e3e` · [字段定义](../../DATASET.md)*
