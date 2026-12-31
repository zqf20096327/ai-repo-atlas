# Skull-boy/scyvera

⭐ 25 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Skull-boy/scyvera) · [官网](https://skull-boy.github.io/scyvera/) · 个人维护

**为 AI agent 声明并运行时强制执行权限边界的治理层**

Scyvera 为 AI agent 提供运行时治理：以 contract.yaml 契约文件声明 agent 可做什么、需人工审批什么、禁止做什么，并在运行时强制执行而非仅文档记录。工作流为扫描（audit 生成 Blast Radius 评分）、起草契约、验证、强制（容器边界或进程内拦截，未声明动作默认拒绝）、证明（哈希链注册表与追踪）。提供通用 Docker 镜像及 Python/TypeScript/Rust 三个运行时包，支持 MCP 服务器暴露五个工具，Rust 运行时实验性支持代理间签名委托令牌。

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

- 契约文件运行时强制执行，未声明动作默认拒绝（fail closed）
- 容器边界：只读根文件系统、丢弃能力、默认拒绝网络
- Python/TypeScript/Rust 三运行时通过同一 59 向量验收语料
- 经 MCP 五工具或 Agent Skill 接入 Claude Code/Codex/OpenCode/Antigravity

## 适用场景

- 为 agent 项目声明权限边界并在运行时拦截越权调用
- 在 CI 中设置审计评分下限并保留治理痕迹
- 限制子 agent 权限不高于父 agent 并共享副作用预算

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: Operational contracts for AI agents: what a system can do, what it can access, and what it must never do — enforced 
> L156: - **Enforce** is default-deny at two depths: undeclared calls raise in-process, and the container

## 星数曲线

```mermaid
xychart-beta
    title "Skull-boy/scyvera 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-01 25 → 2026-12-31 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b3071253987f` · [字段定义](../../DATASET.md)*
