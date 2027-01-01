# Cernanto/cernanto

⭐ 48 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Cernanto/cernanto) · [官网](https://cernanto.com) · 个人维护

**用英文写 AI agent 逻辑，编译成 TypeScript 并持久运行的框架**

面向 AI agent 与工作流开发者：以 `.cern.md` 纯英文文件为源码，由编码助手（Claude Code、Codex 等）编译为带测试的 TypeScript，部署后以持久化方式运行，崩溃后可恢复并复用已记录的模型结果。每个 agent 自动暴露 MCP 服务器与 HTTP API，可从应用或编码助手调用。运行时提供 CRIU 快照、systemd 多机高可用与按负载扩缩。需 Node.js 26+，Linux 上 Claude Code 还需 bubblewrap 与 socat；编译期间会向助手发送源码与相关文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 英文源码编译为经测试验证的 TypeScript，改动留在 Git 审查的英文文件
- 持久化执行：调用、定时器与模型结果入日志，崩溃后恢复续跑
- 每个部署的 agent 自带 MCP 服务器与 HTTP API
- 支持 compiled agent（代码控制步骤）与 loop agent（模型选下一步）两种形态

## 适用场景

- 把团队反复评审的运维流程（工单分派、提醒）写成英文 agent 并部署
- 需要崩溃恢复与可追踪执行的业务自动化 agent
- 在代码层强制校验模型提议动作（如核对零件编号后再预留库存）
- 通过 MCP 将 agent 工具接入 Claude Code 等编码助手

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: A standard AI agent lets a model choose every step, so it can skip one. **Cernanto is a programming language for AI
> L189: - **Durable execution.** Every call, timer and model answer is journaled. After a crash the agent resumes where it

## 星数曲线

```mermaid
xychart-beta
    title "Cernanto/cernanto 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-01"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-25 48 → 2027-01-01 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f0bf830f4359` · [字段定义](../../DATASET.md)*
