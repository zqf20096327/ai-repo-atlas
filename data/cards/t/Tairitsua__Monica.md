# Tairitsua/Monica

⭐ 17 · C# · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Tairitsua/Monica) · [官网](https://monica.dpdns.org/) · 个人维护

**面向 coding agent 协作的 .NET 模块化后端应用框架**

Monica 是一个 MIT 许可的 .NET 应用框架，定位为与 coding agent 协作开发的团队后端基础设施：提供 Building Blocks 与可组合模块（如内置任务调度 JobScheduler.UI）、Blazor 实现的只读 workbench 仪表盘用于检查运行中的作业与请求处理，以及描述项目边界与约定的 Agent Skills 文件。通过 dotnet new 模板生成示例工程，配套行为测试与参考应用；远程调用目前提供 HTTP 传输，gRPC 适配器预留为未来项。当前为 1.0 候选版本（rc.16），公开契约在 1.0 前可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 可组合模块与 Building Blocks，含内置 JobScheduler 及执行记录 workbench
- Agent Skills 与 C# 模板向 coding agent 标示代码归属位置
- Blazor 只读 workbench 用于检查作业执行、模块依赖与请求处理
- dotnet new 模板一键生成三项目分离的示例订单 API

## 适用场景

- 团队让 coding agent 按 Skills 与模板在指定位置添加功能
- 为 ASP.NET Core 项目添加可检查执行记录的定时任务
- 参考应用中演练本地/远程调用放置与事务边界的行为测试

## 场景标签

 · 领域:软件开发框架/后端基础设施

## 证据(README 行号)

> L3: **A .NET application framework for teams working with coding agents.**
> L9: Give your agent a feature request. Monica’s Skills and C# templates show it where the code belongs. Tests and live w
> L98: - Write down the project’s domain boundaries, roles and conventions. The application Skill tells agents what to rea

## 星数曲线

```mermaid
xychart-beta
    title "Tairitsua/Monica 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-22", "2027-01-01"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-12-02 18 → 2027-01-01 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7723cf27476a` · [字段定义](../../DATASET.md)*
