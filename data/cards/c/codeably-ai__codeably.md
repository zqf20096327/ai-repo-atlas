# codeably-ai/codeably

⭐ 56 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/codeably-ai/codeably) · [官网](https://codeably.ai) · 个人维护

**自托管的 agentic 软件工厂：工单进去，验证过的 PR 出来**

codeably 是一个开源 agentic 软件工厂：从任务跟踪器读取工单，推导出规范，在每仓库独立沙箱（.NET/Node/Python 各自工具链镜像）中构建，由独立 reader 逐条核验完成标准并引用分支证据，最终按仓库开出交叉链接的 pull request 并回写工单。生命周期落在 .codeably/ 目录：规范、决策日志、成本与 token 记录。接入 Azure DevOps、Jira、GitHub、GitLab，支持 CLI 单二进制、Docker Compose 与 Kubernetes 部署。另有 pr-review、security-scan 等多条流水线复用同一编排器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工单→规范→沙箱构建→独立核验→PR 的闭环流程
- 独立 reader 逐条核验完成标准并须引用分支证据
- 决策日志、交付说明、token 用量与成本落盘可查
- CLI 单二进制、Docker Compose、Kubernetes 三种部署方式

## 适用场景

- 把跟踪器里的工单自动转成带规范的 PR
- 要求每项完成标准都有分支证据才判定交付
- 自托管环境下让 agent 流水线跑在自己的基础设施上

## 场景标签

`编码 Agent` `代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L17: codeably is an open source agentic software factory, a project led by its creator, Holger Leichsenring. You drop a 
> L55: |Trackers|AI providers|Hosting|

## 星数曲线

```mermaid
xychart-beta
    title "codeably-ai/codeably 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 46 --> 57
    line [47, 50, 51, 53, 55, 56, 56]
```

2026-12-02 47 → 2026-12-25 56（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a721979e7601` · [字段定义](../../DATASET.md)*
