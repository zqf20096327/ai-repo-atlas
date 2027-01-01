# withvibe/withvibe

⭐ 14 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/withvibe/withvibe) · [官网](https://withvibe.dev) · 组织维护

**研发团队自托管的共享 AI 工作区，隔离沙箱协作开发**

自托管的开源 AI 工作区：为产品、设计、QA、支持与工程团队提供隔离沙箱环境，克隆真实仓库到独立分支并生成运行预览，团队成员共享同一 AI 会话共同引导 agent。合并前由安全、代码评审、测试与策略等自动化 agent 门禁检查每个 pull request。通过 Docker Compose 在笔记本或单主机部署，也可在 workspace 设置中指向 AWS Fargate 运行环境；使用 Claude 模型与 Anthropic API key，仓库从 GitHub 克隆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键将真实仓库克隆为带独立分支、服务与实时预览的隔离沙箱
- 全团队共享同一 AI 会话共同引导 agent，无需各自 fork 部署
- 合并前的自动化 agent 门禁：安全、代码评审、QA、策略检查
- 评审工作流存于 Postgres，由管理员在 workspace 设置中编排

## 适用场景

- 研发团队自托管共享 AI 编码环境，代码保留在自己可控的基础设施上
- 非工程角色（产品/设计/QA）与工程师在同一沙箱中协作引导 agent 改代码
- 为团队的每个 pull request 自动化执行安全与 QA 检查门禁

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **The open-source AI workspace where your whole product team ships to your codebase.**
> L5: Product, design, QA, support, and engineering build together in isolated sandboxes with shared AI agents. Automated 
> L37: 2. **Build together.** Product, design, QA, support, and engineering share the same AI session and steer the agent 

## 星数曲线

```mermaid
xychart-beta
    title "withvibe/withvibe 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 15
    line [11, 13, 14, 14]
```

2026-12-03 11 → 2027-01-01 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f53b3128f11f` · [字段定义](../../DATASET.md)*
