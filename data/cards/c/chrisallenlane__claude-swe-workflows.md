# chrisallenlane/claude-swe-workflows

⭐ 21 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/chrisallenlane/claude-swe-workflows) · 个人维护

**面向 Claude Code 用户的可组合软件工程工作流技能集**

以 Claude Code 插件形式分发的一套可组合软件工程技能，按分层架构组织：/implement 实现工单，/scope 规划并生成工单，/review-* 提供只读审计（测试、性能、安全、可访问性、发布检查），/think-* 提供推理反馈，另有 /bug-*、/tidy-*、/refactor 等。/implement、/bug-hunt、/review-repo 支持在预先授权下自主运行，并共享自主性纪律（指挥官意图、风险预算等）。通过 Claude 插件市场两条命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /scope→/implement 的规划到实现流水线，支持单工单到多批次项目
- 6 类 /review-* 只读审计（安全、性能、测试、可访问性、发布、仓库整体）
- /think-* 六种推理技能（头脑风暴、诊断、对抗决策、预验尸等）仅产出反馈不产工件
- /implement、/bug-hunt、/review-repo 支持预授权自主运行

## 适用场景

- 在 Claude Code 中实现单个工单或整批工单
- 规划项目并生成结构化工单
- 发布前做安全审计与就绪检查
- 定位代码库中的技术债并建议重构方向

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A system of composable software engineering workflows for [Claude Code][cc].
> L20: /implement                                 ← one ticket, a batch, or an open-ended goal

## 星数曲线

```mermaid
xychart-beta
    title "chrisallenlane/claude-swe-workflows 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7ef400f698f0` · [字段定义](../../DATASET.md)*
