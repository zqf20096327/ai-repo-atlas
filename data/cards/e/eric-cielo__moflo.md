# eric-cielo/moflo

⭐ 19 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/eric-cielo/moflo) · [官网](https://cielolimitada.com/moflo) · 个人维护

**为 Claude Code 用户提供本地优先的 Agent 编排工具包：记忆、索引与门控**

以 npm 包形式安装进项目的 Claude Code 编排工具包：会话启动时对项目文档、代码结构与测试做语义索引（384 维 all-MiniLM-L6-v2 嵌入，内置 SQLite 存储），通过 hooks 强制“先查记忆再探索文件”与先注册任务再派生子代理；并将会话经验提炼为持久化记忆，支持跨工作树与团队同步。附带 /healer 自诊断、/eldar 项目配置审计、/flo GitHub 工单执行流程与 YAML 定义的 Spell 自动化。完全本地运行，无需 API key 或云服务；仅面向 Claude Code（CLI/IDE/web），不含 Claude Desktop 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义记忆与代码导航索引，hooks 强制 memory-first 探索模式
- SONA/MicroLoRA/EWC++ 学习栈，跨会话保留经验且无 GPU 要求
- Spell 引擎以 YAML 定义多步自动化（命令、代理、条件、循环）
- 首次索引 CPU 升高、之后增量索引；安装后自动裁剪嵌入运行时

## 适用场景

- 让 Claude Code 记住项目经验，新会话不必重新摸索
- 防止 Agent 盲目探索文件浪费 token 与上下文窗口
- 通过 /flo 将 GitHub issue 走完实现到 PR 的流程
- 团队间共享跨项目的持久化学习记忆

## 场景标签

`工作流自动化` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A standalone, opinionated AI agent orchestration toolkit for Claude Code, optimized for local development.**
> L43: - **Fully self-contained** — No external services, no cloud dependencies, no API keys. Everything runs locally on y
> L59: - **Claude Code is the only target** — MoFlo is built and shipped for Anthropic's Claude Code (CLI, IDE extensions,

## 星数曲线

```mermaid
xychart-beta
    title "eric-cielo/moflo 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `66d448914395` · [字段定义](../../DATASET.md)*
