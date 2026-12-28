# sublang-ai/slc

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/sublang-ai/slc) · 个人维护 · 中文 README

**把自然语言工作流编译成可验证多智能体程序的编译器**

slc 是一个 npm 命令行编译器：用户用英文或中文写一段流程描述，它将其规范化、拆为 GEARS "shall" 条目，生成 XState 状态机、验证测试与可运行的 playbook 注册项，由配套 playbook CLI 驱动编码 agent 执行。控制流确定性可审计，LLM 判断仅限各状态内部；shell 命令步骤不走 LLM。要求 Node.js ≥25.5.0，编译前需认证所选 agent CLI，歧义时以退出码 2 停止并向工具输出可操作的问题。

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

- 自然语言（英文/中文）编译为 GEARS 规范、XState 状态机与可运行 playbook
- 中间产物均为可读可编辑文件，并生成回绑规范的验证测试
- 编译与执行经 Claude Code、Codex、OpenCode 等 agent CLI，按角色可选
- 增量重编译按字节比较复用/更新各阶段产物

## 适用场景

- 把文字描述的协作流程变成可审查、可重跑的多 agent 程序
- 让 LLM 判断只发生在状态内部、控制流保持确定性
- 对含 shell 步骤的流程免 LLM 调用直接执行
- 用第二个 agent 复审每次编译步骤

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: orchestration framework. `slc` compiles that paragraph into a spec, a
> L12: state machine, and a runnable **playbook** that drives AI coding agents
> L30:  agent CLIs you already use — Claude Code, Codex, and OpenCode —

## 星数曲线

```mermaid
xychart-beta
    title "sublang-ai/slc 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-16", "2026-12-28"]
    y-axis "stars" 35 --> 42
    line [41, 36, 36]
```

2026-11-29 41 → 2026-12-28 36（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `26332303e62a` · [字段定义](../../DATASET.md)*
