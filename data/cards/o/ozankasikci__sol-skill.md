# ozankasikci/sol-skill

⭐ 32 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/ozankasikci/sol-skill) · 个人维护

**Claude Code 技能：Claude 规划评审、Sol 经 Codex CLI 写代码**

一个 Claude Code 技能，将编程任务拆分给两个模型：Claude 编写任务简报并评审真实 diff，GPT-6.2 Sol 通过 OpenAI Codex CLI 实现代码。工作流含五个阶段：规划、受监督的实现（checkpoint、watchdog、结构化 XML 简报与 summary.json 输出）、重新运行测试的 diff 评审、最多两轮修正、最终报告。支持多 worker 并行（git worktree 隔离）与只读研究模式；实现与评审角色分离，作者声明不自动触发、不信任实现者的自评报告。依赖已安装并登录的 Codex CLI，运行速度较慢（示例单文件改动约 8 分钟）。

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

- 实现与评审由两个不同实验室的模型分离担任
- 结构化 XML 简报（task/acceptance_criteria/non_goals 等块）与 summary.json 报告
- 最多 3 个并行 worker，各自独立 Codex 会话与 git worktree
- 评审阶段由 Claude 自行重跑项目的 test/lint/typecheck 命令

## 适用场景

- 在 Claude Code 中把编码实现委托给第二个模型并保留独立评审
- 对多个独立编程任务做并行实现与合并后统一验证
- 需要隔离实现者与评审者假设的多模型代码工作流

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L8: A Claude Code skill for multi-model AI coding: Claude writes the brief and reviews the real diff, while GPT-6.2 Sol 
> L42: Claude writes the brief → Sol implements → Claude reviews the real diff and re-runs your tests before telling you i
> L52: `/sol` splits the roles across two different models from two different labs.

## 星数曲线

```mermaid
xychart-beta
    title "ozankasikci/sol-skill 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-26", "2026-12-08"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-08 30 → 2026-12-08 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `b7db6a41d7a1` · [字段定义](../../DATASET.md)*
