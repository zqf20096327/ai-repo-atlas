# sublang-ai/slc

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/sublang-ai/slc) · 组织维护 · 中文 README

**把自然语言工作流编译为可检查、可验证的多智能体状态机程序**

slc 是一个 Node.js 命令行编译器：用户以英文或中文段落描述工作流，编译产物包括规范化文本、GEARS 规格条目、XState 状态机及可由 playbook CLI 运行的注册条目。控制流是可检查的确定性状态机，LLM 判断被限制在各状态内部；无需判断的步骤在编译期改写为普通 shell 命令。编译与执行通过用户已有的 agent CLI（Claude Code、Codex、Gemini、OpenCode）按角色选择，可配第二 agent 审查每步编译。支持增量重编译、逐阶段心跳与失速超时，歧义时以问题清单退出（exit 2）。需 Node.js >= 25.5.0，编译前须认证所选 agent。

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

- 散文段落编译为 GEARS 规格 + XState 状态机 + 可运行 playbook
- 无需判断的步骤编译期改写为 shell 命令，不产生 LLM 调用
- 支持 Claude Code/Codex/Gemini/OpenCode 按 agent CLI 按角色选择
- 增量重编译：字节相同输入直接复用，变更阶段带 diff 更新

## 适用场景

- 把一段文字描述的流程固化成可审计的多 agent 工作流
- 让 coder 与 reviewer 两个 agent 在真实 Git 仓库中循环评审代码
- 对中间产物（GEARS/FSM）手工修改后单阶段重编译

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: orchestration framework. `slc` compiles that paragraph into a spec, a
> L26: - **Your agents, per role.** Compilation and execution run through the
> L34: that executes its output): prose → GEARS spec items → XState machine →

## 星数曲线

```mermaid
xychart-beta
    title "sublang-ai/slc 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-16", "2026-12-18"]
    y-axis "stars" 35 --> 42
    line [41, 36, 36]
```

2026-11-19 41 → 2026-12-18 36（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a63491526612` · [字段定义](../../DATASET.md)*
