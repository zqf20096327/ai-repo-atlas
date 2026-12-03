# codeably-ai/codeably

⭐ 47 · C# · MIT · 推送 2026-12-02 · [GitHub](https://github.com/codeably-ai/codeably) · [官网](https://agent-smith.org) · 个人维护

**给开发团队的工单到 PR 自动化代理工厂，自托管运行**

codeably（2026 年 11 月前名 Agent Smith）是一个开源的代理式软件工厂：从工单跟踪器读取工单，派生规格说明，在每个仓库的沙箱中构建，由独立 reader 逐条核验完成标准并引用分支证据，最终开出 PR 并回写工单。流程落盘为 specs、决策日志与含 token 用量和美元成本的运行记录。提供 CLI 单二进制、Docker Compose、Kubernetes 三种托管方式，并附带 pr-review、security-scan 等多条管线。MIT 许可，另有专业服务合作方提供 SLA。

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

- 工单→规格→沙箱构建→PR 的端到端闭环，回写工单链接
- 独立 reader 逐条核验完成标准并引用分支证据，输出交付账目
- 决策日志落盘至 .codeably/decisions/，含每次运行的 token 用量与成本
- Azure DevOps 端到端支持，无需 GitHub 镜像

## 适用场景

- 把跟踪器里的工单自动变成已验证的 PR
- 在自托管基础设施上运行 AI 编码管线
- 事后追溯某次修复为什么选择了方案 A 而不是方案 B
- 对 PR diff 做行级评论式的代码与安全评审

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: codeably is an open source agentic software factory, a project led by its creator, Holger Leichsenring. You drop a 
> L59: |Azure DevOps Boards|Anthropic Claude|CLI single-binary|

## 星数曲线

```mermaid
xychart-beta
    title "codeably-ai/codeably 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-02 47 → 2026-12-03 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `90a9162f511c` · [字段定义](../../DATASET.md)*
