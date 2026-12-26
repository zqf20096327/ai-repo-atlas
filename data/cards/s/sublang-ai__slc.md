# sublang-ai/slc

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/sublang-ai/slc) · 个人维护 · 中文 README

**把自然语言流程描述编译为可检查可运行的多 agent 状态机**

一个 Node.js CLI 编译器：用户用英文或中文写一段流程描述（.md/.txt），slc 将其编译为规范化文本、逐条 'shall' 条目、XState 状态机和可执行的 playbook 工件，驱动 Claude Code、Codex、OpenCode 等 agent CLI 执行。控制流确定性由状态机承担，LLM 判断限于各状态内部；无需判断的步骤在编译期改写为普通 shell 命令。支持逐阶段可审计的中间文件、单阶段重跑、增量重编译与机械检查，歧义时以 SLC_CLARIFICATION 诊断输出问题并停止。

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

- prose → GEARS 规格条目 → XState 状态机 → 可运行 playbook 的多阶段编译管线
- 每个中间产物为可读写文件，支持单阶段重跑（如 slc playbook.gears2fsm）
- 编译期优化将无需判断的步骤改写为 shell 命令，跳过 LLM 调用
- 增量重编译按字节比较复用/更新/重跑各阶段，历史快照存于 .slc/

## 适用场景

- 把一段文字描述的工作流编译成确定性多 agent 流程
- 驱动 coder/reviewer 两个 agent 在 Git 仓库中完成代码评审循环
- 需要可审计、可验证的 agent 编排产物时替代纯 prompt 编排

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: _The SubLang Compiler: describe a workflow in a paragraph of prose, get a
> L11: orchestration framework. `slc` compiles that paragraph into a spec, a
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `79526c4d4255` · [字段定义](../../DATASET.md)*
