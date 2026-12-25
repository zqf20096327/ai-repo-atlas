# microsoft/frontier-sre-agent-rvas

⭐ 10 · HTML · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/frontier-sre-agent-rvas) · [官网](https://microsoft.github.io/frontier-sre-agent-rvas/) · 组织维护

**针对 Azure SRE Agent 的动手实验与挑战集合，按三条轨道组织**

微软提供的 Azure SRE Agent 实验仓库，包含三条轨道共 35 个挑战：Azure Operations（20 个，覆盖可观测性、自主事件响应、FinOps）、SQL Server DBA（10 个，基于只读 SQL Server MCP 服务器做数据库诊断）、App Service 事件响应（5 个）。提供场景浏览器网页（web/index.html）、用例框架脚本、Terraform 部署与预检脚本。运行要求 Linux Bash 环境（Codespaces/WSL2/Ubuntu/Dev Container），需要 Azure 订阅与 Terraform 1.5+，明确不支持 PowerShell/CMD/macOS shell。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条轨道共 35 个实验挑战（Azure Operations/SQL Server DBA/App Service 事件响应）
- 带只读 SQL Server MCP 服务器与自定义 agent 构建资源
- 提供预检脚本与 Terraform 部署流程
- web/index.html 提供可搜索的用例场景浏览器

## 适用场景

- 在实验环境中学习 Azure SRE Agent 的技能、MCP 与响应计划机制
- 演练 Azure 工作负载的事件调查与成本审查
- 搭建只读数据库诊断的 DBA agent

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: Build and test Azure SRE Agent capabilities in hands-on labs. Use the tools, runbooks, and automation here to invest
> L14: |Azure Operations|20|Agent fundamentals, Azure observability, autonomous incident response, and FinOps|
> L92: **Run all lab commands in Linux Bash.** Use the supplied Dev Container in

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/frontier-sre-agent-rvas 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `90b9097ac5c9` · [字段定义](../../DATASET.md)*
