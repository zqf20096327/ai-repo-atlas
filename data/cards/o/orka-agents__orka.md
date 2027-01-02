# orka-agents/orka

⭐ 58 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/orka-agents/orka) · [官网](https://orka-agents.github.io/orka/) · 组织维护

**在 Kubernetes 集群上运行 AI agent 的编排平台**

Orka 是一个面向 Kubernetes 的多 agent 编排平台：用户以 YAML 定义 Task，平台在 Pod 中运行并可通过 REST API、CLI 或内置 dashboard 读取结果。Task 支持三类工作：调用模型（Anthropic/OpenAI/Azure OpenAI 及兼容端点）、运行编码 agent（Codex/Claude Code/Copilot CLI/OpenCode，可操作 git 仓库并开 PR）、以及运行任意容器命令。密钥保留在集群 Secrets 内，用户与 CI 使用作用域 token。安装依赖集群、kubectl 与 Helm；README 声明项目处于实验阶段，不建议生产使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- YAML Task 定义，Pod 中隔离运行，经 REST API/CLI/dashboard 读取结果
- 三类 Task：模型调用、编码 agent（Codex/Claude Code/Copilot/OpenCode）、容器命令
- 模型密钥不出集群，人员与 CI 使用作用域 token
- 提供 OpenAI 与 Anthropic 兼容端点供既有工具接入

## 适用场景

- 在每个 PR 上自动排队代码评审 Task 并回贴结论
- 给 issue 打标签后由 agent 规划、实现并提交 PR
- 夜间定时跑依赖审计、安全扫描或报告
- 团队共用模型而不向个人分发 provider 密钥

## 场景标签

`多智能体` `编码 Agent` `代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Run AI agents on your Kubernetes cluster. The keys stay in the cluster.**
> L22: - **Ask a model.** Orka's own AI worker talks to Anthropic, OpenAI, Azure OpenAI, or any

## 星数曲线

```mermaid
xychart-beta
    title "orka-agents/orka 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 59
    line [52, 53, 54, 55, 56, 57, 56, 57, 58, 58]
```

2026-12-04 52 → 2027-01-02 58（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9367d3029199` · [字段定义](../../DATASET.md)*
