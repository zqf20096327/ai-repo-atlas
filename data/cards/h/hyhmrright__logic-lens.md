# hyhmrright/logic-lens

⭐ 25 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/hyhmrright/logic-lens) · [官网](https://github.com/hyhmrright/logic-lens) · 个人维护

**给 AI 编码助手用的逻辑优先代码审查技能包与 CLI**

面向编程助手的代码审查工具包：核心为工具中立的 Markdown 技能集，附可选 Python CLI 执行只读仓库审查。每个确认发现须按 Premises→Trace→Divergence→Trigger→Remedy 流程给出触发输入、最小修复与验证状态，并按 L1-L9 风险分类（类型契约违背、异步风险等）。Codex 为默认测试后端，也可经 command adapter 接入其他 CLI；README 的试点评测披露技能候选未证明优于纯模型基线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个技能：review/explain/diff/locate/health/fix-all
- 发现须附触发输入与验证状态的 Iron Law 报告结构
- 只读审查策略，运行于隔离源码副本不改动检出
- 自带 104 个合成用例与历史仓库发现语料做评估

## 适用场景

- 让 Claude Code/Codex CLI 等助手按逻辑追踪流程审查代码
- 定位已确认失败的根因并向前验证
- 对比两个版本的可观察行为等价性
- 对模块/仓库做逻辑风险健康检查

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Logic-first bug investigation for coding assistants: establish behavioral contracts,
> L11: portable packaging and evaluations. Codex is the default tested execution backend.
> L17: Prerequisites for CLI execution: Python 3.11+, Git and an authenticated Codex CLI.

## 星数曲线

```mermaid
xychart-beta
    title "hyhmrright/logic-lens 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-24 25 → 2026-12-23 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b1c73ad561e3` · [字段定义](../../DATASET.md)*
