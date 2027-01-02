# codeably-ai/codeably

⭐ 58 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/codeably-ai/codeably) · [官网](https://codeably.ai) · 个人维护

**自托管 agentic 软件工厂：工单进，经审核的 PR 出**

开源的自托管软件工厂：从工单跟踪器读取工单，推导出带验收标准的规格，在按仓库隔离的沙箱（各自工具链容器）中构建，每个仓库开一个互链的 PR，并把 PR 写回工单。关键机制包括：独立 reader 逐条核验验收标准并引用分支证据、阻塞式 commit hook、决策与成本记录落盘于 .codeably/ 目录。提供 CLI 单二进制、Docker Compose、Kubernetes 三种部署方式，另有 pr-review、security-scan 等多条流水线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工单→规格→沙箱构建→PR 的端到端流水线，PR 写回工单
- 独立 reader 逐条核验 done 标准，必须引用分支上的证据
- 每次运行的 LLM 调用、决策替代方案与美元成本均有留痕
- 支持 Azure DevOps/Jira/GitHub/GitLab 与多种 AI provider，含本地 Ollama

## 适用场景

- 让团队工单自动走完规格、实现与 PR 流程，开发者仍负责审核
- Azure DevOps Boards + Azure Repos 全链路不经过 GitHub
- 需要留存规格、决策与成本的审计痕迹
- 非工程人员在对话中构建带实时预览的小应用

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: codeably is an open source software factory that runs on your infrastructure, a project led by its creator, Holger 
> L23: Lifecycle: ticket → orchestrator → sandboxes → pull requests → resolved
> L63: ||Ollama (local)||

## 星数曲线

```mermaid
xychart-beta
    title "codeably-ai/codeably 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 46 --> 58
    line [47, 50, 51, 53, 55, 56, 57, 57]
```

2026-12-04 47 → 2027-01-02 57（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9ad4ec19290d` · [字段定义](../../DATASET.md)*
