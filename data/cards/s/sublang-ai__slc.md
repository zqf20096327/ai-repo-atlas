# sublang-ai/slc

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/sublang-ai/slc) · 个人维护 · 中文 README

**把自然语言工作流编译为可验证状态机的工具**

slc 将英文或中文段落式工作流描述编译为规范化文本、GEARS 条目、XState 状态机与可运行的 playbook 产物，驱动 AI 编码 agent 执行。控制流确定可审计，LLM 判断仅限于状态内部；无需判断的步骤在编译期改写为纯 shell 命令。编译经由 Claude Code、Codex、OpenCode 等 agent CLI 执行，支持增量重编译、逐阶段产物编辑重跑、缺失或歧义行为时输出澄清问题并以退出码 2 停止。需要 Node.js >= 25.5.0 与已认证的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 散文→GEARS spec→XState 状态机→可运行 playbook 的多阶段编译
- 无判断步骤编译期改写为 shell 命令，无 LLM 调用
- 增量重编译：输入字节相同则复用产物
- 歧义/矛盾行为时输出结构化澄清诊断（SLC_CLARIFICATION）

## 适用场景

- 把段落式流程描述编译为可审计的多 agent 工作流
- 双 agent 代码评审循环在 Git 仓库中迭代修复
- 以确定性状态机替代纯 prompt 编排

## 场景标签

`工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L11: orchestration framework. `slc` compiles that paragraph into a spec, a
> L12: state machine, and a runnable **playbook** that drives AI coding agents
> L26: - **Your agents, per role.** Compilation and execution run through the

## 星数曲线

```mermaid
xychart-beta
    title "sublang-ai/slc 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 35 --> 42
    line [41, 36, 36]
```

2026-11-27 41 → 2026-12-26 36（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2d548e69465e` · [字段定义](../../DATASET.md)*
