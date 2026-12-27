# dean0x/devflow

⭐ 23 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/dean0x/devflow) · [官网](https://dean0x.github.io/x/devflow/) · 个人维护

**Claude Code 的元编排层：多 agent 审查与合规流水线**

以 npm 包形式安装到 Claude Code 的命令框架，覆盖从探索、研究、规划、实现到代码审查、调试、发布的十个命令阶段。核心机制是多 agent 分工：最多 20 个各司其职的审查者、triage 评审团裁决发现、写代码的 agent 不做最终裁定。支持按 agent 选择不同模型提供方并配置回退，学习成果写入 git 供团队共享。合规模块针对 GDPR、HIPAA 等 6 种框架，将证据固定在 pull request 上。依赖 Claude Code、Node.js 22.15+、git 与 gh。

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

- 10 个斜杠命令覆盖 explore 到 release 的完整流程
- 最多 20 个专职审查 agent，发现附带严重度、置信度与修复建议
- triage 机制裁决审查发现，区分真实问题与噪音
- 合规模块覆盖 GDPR/HIPAA/PCI DSS/SOC 2/ISO 27001/SOX 六种框架

## 适用场景

- 在合并前用多 agent 审查板拦截代码缺陷
- 按行业合规框架在 PR 上固定测试与修复证据
- 一句话需求经 plan/implement 流程产出 PR
- 团队通过 git 共享 Devflow 对代码库学到的知识

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L57: A harness runs one agent. A meta harness runs the whole organization. Devflow covers every stage, from the first qu
> L76: Let Claude plan, Codex review and Kimi test. Choose the provider, the model and the effort for each agent, with Cur
> L111: You need Claude Code, Node.js 22.15 or later (not version 23), git and the `gh` command.

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/devflow 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-27"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-11-28 21 → 2026-12-27 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b02302bf46ff` · [字段定义](../../DATASET.md)*
