# microsoft/apm

⭐ 4,575 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**为 AI agent 供应链做依赖管理的包管理器**

APM 将 coding agent 加载的 skills、prompts、plugins、hooks 与 MCP 服务器当作依赖管理：一份 apm.yml 声明，apm install 按各 harness 的原生格式写入并生成含 commit 与 SHA-256 哈希的 lockfile，实现可移植、可复现与可审计（漂移检测、内容扫描、审批机制），并支持组织级策略管控与 CI 集成。面向在企业多仓库、多 harness 环境中规模化运行 coding agent 的团队。无账号与注册中心，包直接来自 git。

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

- 一个 manifest 写入 Copilot、Claude Code、Cursor、Codex 等多种 harness 的原生格式
- lockfile 固定 commit 并记录每文件 SHA-256，不匹配即拒绝
- apm audit 支持漂移检测与 CI PR 检查，含隐藏 Unicode 指令扫描
- 组织级 apm-policy.yml 管控允许的来源、MCP 服务器与可执行文件

## 适用场景

- 团队统一管理各仓库中 agent 加载的 skills 与 MCP 服务器
- 在 CI 中校验 agent 依赖未被漂移或篡改
- 企业发布内部 marketplace 供各仓库按名安装合规插件

## 场景标签

 · 领域:开发工具/Agent 基础设施

## 证据(README 行号)

> L3: **An open-source, community-driven dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4368 --> 4593
    line [4386, 4394, 4401, 4413, 4424, 4428, 4434, 4440, 4452, 4456, 4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4536, 4546, 4550, 4559, 4561, 4564, 4575]
```

2026-11-17 4,386 → 2026-12-16 4,575（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `5da9fb737a75` · [字段定义](../../DATASET.md)*
