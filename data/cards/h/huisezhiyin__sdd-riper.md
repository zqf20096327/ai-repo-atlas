# huisezhiyin/sdd-riper

⭐ 342 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/huisezhiyin/sdd-riper) · 个人维护

**为 agentic coding 提供检查点、审批与验证的控制平面**

SDD-RIPER 是一个仓库原生的 AI 编码代理 harness，由四个 skill 组成：sdd-riper-one-light/sdd-riper-one 控制执行流程（检查点、最小规格、验证、反向同步），codemap 生成面向 agent 的代码索引，new-chat-ready 生成会话交接包并保护未提交改动。核心机制包括复述任务、无规格不写码、无审批不执行、以证据证明完成。面向使用 Codex、Claude Code 等 agentic 编码环境的开发者。以 MITNC-1.0 许可发布，其中附加 NO CLAUDE 条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四条硬规则：复述优先、无规格不写码、无审批不执行、以证据完成
- 四个 skill：轻量/严格执行控制、codemap 代码索引、new-chat-ready 交接包
- 三层上下文边界：任务规格、项目知识、系统级默认（AGENTS.md）
- 多仓库工作协议与项目记忆同步候选的隐私路由规则

## 适用场景

- 日常编码、文档、bugfix 中用轻量 harness 控制 agent 行为
- 高风险多文件重构时切换到带 RIPER 门的严格协议
- 接手陌生代码库时先建 codemap 地形索引再改码
- 长停顿或换会话前生成交接包并保护脏工作区

## 场景标签

`编码 Agent` `Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L13: SDD-RIPER is a small, repo-native harness for that control problem. It is not a magic prompt and it is not heavywei
> L25: - `sdd-riper-one-light` and `sdd-riper-one` control execution, checkpoints, validation, and reverse sync.
> L71: For Codex, Claude Code, and other agentic coding environments, the smallest useful repo layout is:

## 星数曲线

```mermaid
xychart-beta
    title "huisezhiyin/sdd-riper 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-25"]
    y-axis "stars" 340 --> 345
    line [342, 343, 342, 343, 344, 342, 341, 342, 342]
```

2026-11-26 342 → 2026-12-25 342（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `baa95514a056` · [字段定义](../../DATASET.md)*
