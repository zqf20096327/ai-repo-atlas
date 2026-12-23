# sublang-ai/slc

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sublang-ai/slc) · 组织维护

**把自然语言工作流编译为可验证多智能体程序的编译器**

slc 是一个命令行编译器：用户用英文或中文段落描述工作流，编译产出 GEARS 规格项、XState 状态机和可运行的 playbook 注册条目，驱动 AI coding agent 执行。控制流是可检查的确定性状态机，LLM 判断被限制在各状态内部；无需判断的步骤在编译期改写为普通 shell 命令。支持增量重编译、逐阶段产物编辑、编译歧义时的澄清提问机制，产物均以文件形式可审计。通过 Claude Code、Codex、OpenCode 等 agent CLI 执行编译与运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言段落编译为 GEARS 规格、XState 状态机与可运行 playbook
- 控制流确定可审计，每阶段产物为可读可编辑文件
- 编译期把无需判断的步骤改写为 shell 命令，不调用 LLM
- 支持增量重编译（Reuse/Update/Ordinary 策略）与歧义澄清退出码 2

## 适用场景

- 用一段文字描述双人代码评审流程并自动执行
- 把团队 SOP 编译为可验证、可重放的 agent 工作流
- 需要确定性控制流而非提示词即兴编排的多 agent 编排

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: orchestration framework. `slc` compiles that paragraph into a spec, a
> L12: state machine, and a runnable **playbook** that drives AI coding agents
> L34: that executes its output): prose → GEARS spec items → XState machine →

## 星数曲线

```mermaid
xychart-beta
    title "sublang-ai/slc 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-23"]
    y-axis "stars" 35 --> 42
    line [41, 36, 36]
```

2026-11-24 41 → 2026-12-23 36（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3655b993d28b` · [字段定义](../../DATASET.md)*
