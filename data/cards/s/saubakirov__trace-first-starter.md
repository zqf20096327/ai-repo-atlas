# saubakirov/trace-first-starter

⭐ 34 · HTML · MIT · 推送 2026-12-21 · [GitHub](https://github.com/saubakirov/trace-first-starter) · [官网](https://tfw.saubakirov.kz/) · 个人维护 · 中文 README

**给团队与 AI agent 的可追溯协作方法论启动套件**

Trace-First Workflow (TFW) 是一套人机协作方法论的项目级框架文件：通过 Trace 保存决策、证据、约束与当前状态，使下一位授权成员或 agent 会话能从检查点继续工作。提供 Assisted 与 Full 两个版本，后者包含 HL→RES→TS→ONB→RF→REVIEW 生命周期及 /tfw-plan、/tfw-handoff、/tfw-review 等 agent 命令与 Claude Code、Cursor、Codex 等工具适配模板；通过 git 稀疏检出到目标项目根目录使用。明确声明不承诺自动求真或 agent 独立权威。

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

- Assisted 与 Full 两个 Edition，按工作规模选择纪律强度
- /tfw-* 系列 agent 命令：规划、交接、独立评审等
- 为 Claude Code、Cursor、Antigravity、Codex、OpenCode 提供适配模板
- 领域无关：适用于软件、分析、研究、写作、教学等

## 适用场景

- 团队中策略与架构决策需要跨会话、跨成员延续时引入 TFW
- 研究与分析项目希望保留每轮迭代的假设与证据
- 让新成员或新 agent 会话从检查点恢复被中断的任务

## 场景标签

 · 领域:开发流程/知识管理

## 证据(README 行号)

> L21: Trace-First Workflow (TFW) makes that work inspectable and continuable. **TFW is a methodology for joint human–AI w
> L103: **Which AI tools work with TFW?**
> L104: Any tool that can read project files can follow the method. Adapter templates exist for Claude Code, Cursor, Antig

## 星数曲线

```mermaid
xychart-beta
    title "saubakirov/trace-first-starter 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-25", "2026-12-26"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-27 32 → 2026-12-26 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `15f6827585a4` · [字段定义](../../DATASET.md)*
