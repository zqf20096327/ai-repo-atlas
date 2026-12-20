# Skull-boy/scyvera

⭐ 25 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Skull-boy/scyvera) · [官网](https://skull-boy.github.io/scyvera/) · 个人维护

**给 AI agent 声明并运行时强制执行行为边界的治理层**

以契约文件声明 agent 可做什么、需人工审批什么、绝不能做什么，并在运行时强制执行而非仅文档化。工作流为扫描环境生成契约草案（schema v1.1）、验证 lint、两层强制：容器内受限进程（只读根文件系统、默认拒绝网络）与进程内调用门控（未声明动作 fail-closed）。提供 Python/TypeScript/Rust 三运行时与通用镜像，共享 59 向量验收语料，并支持通过 MCP 向 agent host 暴露五个工具、审计追溯与哈希链注册表。README 明示若干局限，如调用点门控可绕过、不检查第三方库内部行为。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 契约即文件：同一契约字节由容器与三种原生运行时共同强制
- 两层强制：scyvera up 容器边界 + 进程内 fail-closed 门控
- 59 向量共享验收语料，运行时通过子集即不符
- scyvera serve-mcp 五工具接入 agent host，含 Claude Code/Codex/OpenCode/Antigravity 技能包

## 适用场景

- 为生产中的 agent 声明权限边界并在运行时拦截未声明动作
- 对 agent 运行做审计追溯，证明其受哪个契约版本治理
- 在 CI 中对仓库做确定性能力扫描并设分数下限

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Operational contracts for AI agents: what a system can do, what it can access, and what it must never do — enforced 
> L11: MCP and A2A standardize how agents talk to tools and to each other. Scyvera defines the layer above
> L151: - **Enforce** is default-deny at two depths: undeclared calls raise in-process, and the container

## 星数曲线

```mermaid
xychart-beta
    title "Skull-boy/scyvera 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-20"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-22 25 → 2026-12-20 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c7b1a69b5602` · [字段定义](../../DATASET.md)*
