# dean0x/devflow

⭐ 23 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dean0x/devflow) · [官网](https://dean0x.github.io/x/devflow/) · 个人维护

**为 Claude Code 提供多 agent 工程组织的元编排框架**

以 CLI/插件形式运行的 Claude Code 元编排框架（meta harness）：通过 /devflow:plan、implement、code-review、debug、release 等 10 个命令，将规划、实现、评审、修复到发布组织为 23 个多角色 agent 流程，含最多 20 个分工评审者与 triage 判决机制。可为每个 agent 指定 provider 与模型并配置回退；内置 GDPR/HIPAA/SOC 2 等六种合规框架检查与 PR 证据留痕；通过 git 沉淀功能知识与可选会话归档实现跨迭代学习。依赖 Claude Code、Node.js 22.15+、git 与 gh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个 agent 覆盖规划、实现、攻击、判决、修复的完整流程
- 每个 agent 可指定 provider/model/effort，含回退机制
- 内置 GDPR/HIPAA/PCI DSS/SOC 2/ISO 27001/SOX 六种合规框架评审
- 42 个专家技能包与随代码演进的功能知识库（经 git 共享）

## 适用场景

- 一条命令从需求描述到符合企业标准的 PR
- 合并前对分支做多维度安全/性能/回归评审
- 受监管行业代码变更的合规检查与审计证据生成

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: 23 agents plan, code, test, attack, judge and fix, to bring your pull request to enterprise standards. You approve t
> L52: A harness runs one agent. A meta harness runs the whole organization. Devflow covers every stage, from the first qu
> L106: You need Claude Code, Node.js 22.15 or later (not version 23), git and the `gh` command.

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/devflow 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-11-27 21 → 2026-12-26 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `944a0eb9ce5f` · [字段定义](../../DATASET.md)*
