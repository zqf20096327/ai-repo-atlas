# holgerleichsenring/agent-smith

⭐ 47 · C# · MIT · 推送 2026-11-29 · [GitHub](https://github.com/holgerleichsenring/agent-smith) · [官网](https://agent-smith.org) · 个人维护

**自托管 agentic 工厂：工单进、规格书出、验证后生成 PR**

自托管的开源 agentic 软件工厂：用户向 Azure DevOps/Jira/GitHub/GitLab 投入工单，系统读取工单生成规格书，在按语言定制的沙箱（dotnet/node/python 镜像）中按规格施工，每个仓库开一个互相关联的 PR，并回写工单。关键机制：独立 reader 逐条核验完成标准并引用分支证据作为交付判定，未达标以 draft PR 提交并列明缺口；推理过程落盘为 specs/decisions/运行账目（token 与美元成本）。以单二进制 CLI、Docker Compose 或 Kubernetes 部署，提供仪表盘与 Slack/Teams 对话入口，附带 pr-review、security-scan 等多条管线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工单→规格→沙箱构建→逐条核验→PR 的完整闭环
- 独立 reader 逐条核验 done-list 并引用分支证据作为唯一交付判定
- 每次运行的 LLM 调用、决策与成本在仪表盘逐步可查
- 提供 pr-review、security-scan、api-security-scan、legal-analysis 等多条管线

## 适用场景

- 从工单跟踪器直接产出经核验的 pull request
- 对接 Azure DevOps Boards 与 Azure Repos 全流程无需 GitHub 镜像
- 在基础设施内自托管 AI 编码流水线并保留决策记录
- 对已有 PR 做带证据的复核与安全扫描

## 场景标签

`编码 Agent` `代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L19: codeably is an open source agentic software factory, a project led by its creator, Holger Leichsenring. You drop a 
> L27: You drop a ticket into your tracker. codeably reads it and derives a specification: the specs the work needs and, p
> L35: Green tests aren't the verdict. After a spec's verification passes, a separate reader goes through its done-list on

## 星数曲线

```mermaid
xychart-beta
    title "holgerleichsenring/agent-smith 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-19", "2026-11-22", "2026-12-01"]
    y-axis "stars" 30 --> 48
    line [39, 40, 41, 31, 41, 42, 44, 45, 46, 47, 47]
```

2026-10-29 39 → 2026-12-01 47（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ba27e1452aef` · [字段定义](../../DATASET.md)*
