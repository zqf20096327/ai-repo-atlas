# sublang-ai/slc

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/sublang-ai/slc) · 组织维护 · 中文 README

**把自然语言工作流编译成可验证的多 Agent 状态机程序**

slc 是一个 Node.js CLI 编译器：用户用英文或中文段落描述工作流程（无需 DSL 或编排框架），编译为 GEARS 规范条目、XState 状态机和可运行的 playbook，驱动 Claude Code、Codex、OpenCode 等编码 Agent 执行。控制流确定性可审计，每个中间产物都是可读可编辑的文件；无判断需求的步骤在编译期改写为普通 shell 命令以免除 LLM 调用。支持增量重编译、歧义时的澄清问答机制与机械检查。需 Node.js ≥25.5.0 并预先认证所选 Agent。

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

- 将中英文散文描述编译为可检查的 XState 状态机与可运行 playbook
- 编译与执行通过用户已有的 Agent CLI（Claude Code/Codex/OpenCode），按角色可选
- 无判断步骤编译期降级为纯 shell 命令，不调用 LLM
- 增量重编译：输入未变的阶段直接复用产物

## 适用场景

- 用一段中文/英文描述生成由 AI 编码 Agent 执行的工作流
- 需要对 Agent 流程的控制流做审计与版本化管理的团队
- 在代码评审循环中让 coder 与 reviewer Agent 自动协作迭代

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: orchestration framework. `slc` compiles that paragraph into a spec, a
> L12: state machine, and a runnable **playbook** that drives AI coding agents
> L26: - **Your agents, per role.** Compilation and execution run through the

## 星数曲线

```mermaid
xychart-beta
    title "sublang-ai/slc 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-16", "2026-12-21"]
    y-axis "stars" 35 --> 42
    line [41, 36, 36]
```

2026-11-22 41 → 2026-12-21 36（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b974da3818ed` · [字段定义](../../DATASET.md)*
