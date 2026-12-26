# Skull-boy/scyvera

⭐ 25 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Skull-boy/scyvera) · [官网](https://skull-boy.github.io/scyvera/) · 个人维护

**AI agent 运行时治理层：声明、执行并证明 agent 权限边界**

以契约文件定义 AI agent 可做什么、需人审批什么、绝不能做什么，在运行时强制执行而非仅写入文档。工作流为扫描环境生成契约草稿、校验 lint、两级强制（容器边界与进程内 gate，未声明动作默认拒绝），并提供哈希链注册表与评估追踪以事后证明。提供通用容器镜像与 Python/TypeScript/Rust 三个运行时，通过共享 59 向量一致性测试集验证；MCP 服务器暴露五个工具供 agent 主机调用；Rust 运行时的 agent 间委派为实验特性。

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

- 契约文件为唯一工件，三个原生运行时与通用镜像读取同一字节并执行
- 两级强制：容器边界（只读 rootfs、默认拒网）与进程内默认拒绝 gate
- MCP 服务器（serve-mcp）与 Agent Skill 供 Claude Code、Codex、OpenCode、Antigravity 等主机接入
- 哈希链注册表与时间回溯查询，可证明哪个契约治理了哪次运行

## 适用场景

- 上线 agent 前声明权限边界并要求人工审批敏感操作
- 用审计扫描了解代码库中 agent 实际可触达的能力
- 在 CI 中对 agent 行为设置准入检查与审计追踪
- 多 agent 委派场景下限制子 agent 权限不超出父级

## 场景标签

 · 领域:AI agent 基础设施/治理

## 证据(README 行号)

> L11: MCP and A2A standardize how agents talk to tools and to each other. Scyvera defines the layer above
> L156: - **Enforce** is default-deny at two depths: undeclared calls raise in-process, and the container

## 星数曲线

```mermaid
xychart-beta
    title "Skull-boy/scyvera 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-27 25 → 2026-12-26 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e8b163e24e1a` · [字段定义](../../DATASET.md)*
