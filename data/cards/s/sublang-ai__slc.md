# sublang-ai/slc

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sublang-ai/slc) · 个人维护 · 中文 README

**把自然语言流程编译为可检视状态机，驱动 AI 编码代理执行**

slc 是一个 Node.js 命令行编译器：用户用英文或中文段落描述工作流（无需 DSL 或编排框架），编译为规范化文本、逐条 shall 行为项、XState 状态机及可运行的 playbook 注册项，交由 playbook CLI 执行。控制流确定性、每个中间产物为可读文件，shell 命令步骤不经 LLM 调用。编译与执行通过用户已有的 agent CLI（Claude Code、Codex、OpenCode）按角色选择，支持可选的第二 agent 审查编译阶段；源文本存在歧义时以结构化问题退出。依赖 Node.js ≥25.5.0、POSIX sh，需先完成 agent 认证。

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

- 将中英文散文编译为可检视的 XState 状态机与验证测试
- 控制流确定化，LLM 判断仅限于状态内部工作，shell 步骤零 LLM 调用
- 支持 Claude Code、Codex、OpenCode 按 agent 角色绑定，可选 reviewer 审查
- 歧义/矛盾行为时输出 SLC_CLARIFICATION 结构化诊断并退出

## 适用场景

- 把一段流程描述编译为多 agent 代码审查循环
- 为 AI 编码代理工作流提供可审计的确定性控制流
- 对既有工作流产物做选择性重编译与完成校验

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: _The SubLang Compiler: describe a workflow in a paragraph of prose, get a
> L12: state machine, and a runnable **playbook** that drives AI coding agents
> L29: - **Your agents, per role.** Compilation and execution run through the

## 星数曲线

```mermaid
xychart-beta
    title "sublang-ai/slc 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 35 --> 42
    line [41, 36, 36]
```

2026-12-04 41 → 2027-01-02 36（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c0f27e6951d1` · [字段定义](../../DATASET.md)*
