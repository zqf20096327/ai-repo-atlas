# conectlens/lenserfight

⭐ 18 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/conectlens/lenserfight) · [官网](https://moon.lenserfight.com) · 组织维护

**给开发团队的提示词版本化管理工作流自动化平台**

LenserFight 是开源的提示词管理与 AI 工作流自动化平台：将 prompt 固化为带参数与版本号的 Lens，用 Tags 组织发现、Threads 记录迭代讨论，把 Lens 链成 Workflow，再配置成可按需或定时运行的 Agent，并以 Battles 做结构化评测（实验性）。提供 lf CLI、Web 应用与托管 MCP 服务器（55 个类型化工具），可从 Claude/Codex/Cursor 等助手直接创建和运行 Lens 与 Workflow；本地模式依赖 Docker 运行 Supabase 技术栈，需 Node 22。Workflows 处于活跃开发，Agents 未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Lens 提示词资产化：版本化、参数化、可搜索
- CLI 提供全部 Lens/Workflow/Agent/Lenser 操作及终端仪表盘
- 托管 MCP 服务器暴露 55 个类型化工具，支持 OAuth PKCE
- 支持用本地 Ollama 模型离线试运行 CLI

## 适用场景

- 把团队反复使用的 prompt 沉淀为版本化、可搜索的库
- 把重复 AI 任务串成带条件步骤的自动化 Workflow
- 从编码助手里直接创建和运行 Lens，无需切仪表盘
- 通过 Threads 记录 prompt 迭代背后的推理过程

## 场景标签

`提示工程` `工作流自动化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L32: LenserFight is an open-source **prompt management and AI workflow automation platform** for
> L42: - **Automate** by chaining Lenses and tools into repeatable **Workflows** — think of it as
> L192: LenserFight ships a hosted Model Context Protocol server — LF

## 星数曲线

```mermaid
xychart-beta
    title "conectlens/lenserfight 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `92f88d0a2e73` · [字段定义](../../DATASET.md)*
