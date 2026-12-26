# agent-ix/quoin

⭐ 20 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/agent-ix/quoin) · 个人维护

**给用 Claude Code 的开发者写规范并按规范验证实现的 CLI**

Quoin 是一个命令行工具兼 agent 插件，用于编写和校验软件规范：以 Quire 模块定义需求、验收标准及其关系的 Markdown 词汇，提供 specify/spec-review/spec-to-plan 等技能完成规范撰写、评审与实施计划生成。通过在 Rust/Python/TypeScript/Java 等多种语言的测试上打标签，把验收标准与测试关联并记录证据，可输出测试矩阵、审计证据缺口并做差距分析。规范对齐 ISO/IEC/IEEE 29148。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Quire 模块定义规范词汇并校验，对齐 ISO/IEC/IEEE 29148
- 通过测试标注（如 Java 的 Trace/Implements 注解）关联验收标准与证据
- 提供 spec-review、spec-to-plan、gap-analysis 等 agent 工作流
- 支持导入 ReqIF 格式的需求记录

## 适用场景

- 在 Claude Code 中按规范驱动流程编写需求与验收标准
- 检查哪些验收标准缺少可追溯的测试证据
- 把已写好的规范转成实施计划并核查实现符合度

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Quoin is a command-line tool and agent plugin for authoring and verifying
> L10: which criteria have verification evidence. The agent plugin adds workflows for
> L33: 2. Tag tests with the acceptance criteria they exercise. Quoin reads tests

## 星数曲线

```mermaid
xychart-beta
    title "agent-ix/quoin 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bb0beba02b7b` · [字段定义](../../DATASET.md)*
