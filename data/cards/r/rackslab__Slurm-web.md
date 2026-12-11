# rackslab/Slurm-web

⭐ 625 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/rackslab/Slurm-web) · [官网](https://slurm-web.com) · 组织维护

**为基于 Slurm 的 HPC/AI 集群提供 Web 监控仪表盘**

面向基于 Slurm 的 HPC 集群的开源 Web 仪表盘，在浏览器中提供作业跟踪、筛选排序、节点状态 2D/3D 可视化与机架拓扑、GPU 资源利用率监控、调度统计及作业控制（取消/挂起/释放）等界面，并支持多集群、LDAP 与 OIDC 单点登录认证、RBAC 权限、透明缓存和 Prometheus 指标集成。目标用户为需要图形化监控 Slurm 集群（含 AI 集群）的组织与集群管理员。通过容器或多数 Linux 发行版的系统包安装，采用 MIT 许可，Rackslab 另提供带 SLA 的企业/OEM 支持服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式仪表盘展示资源与作业状态，支持实时更新与即时筛选排序
- 节点状态 2D/3D 可视化与机架拓扑、GPU 资源利用率监控
- LDAP/Active Directory 与 OIDC 单点登录认证及高级 RBAC 权限管理
- 多集群支持、透明缓存及 Prometheus/CEEMS 指标集成

## 适用场景

- 在浏览器中监控组织内 Slurm HPC 超算集群的作业与资源状态
- 查看 GPU 资源利用率并跟踪 AI 训练作业
- 通过图形界面执行取消、挂起、释放等作业控制操作
- 对多集群环境进行统一的可视化监控与权限管理

## 场景标签

 · 领域:HPC/集群管理

## 证据(README 行号)

> L10: Slurm-web is an open source web dashboard for Slurm based HPC clusters.
> L16: Slurm-web provides a clear graphical user interface with views to track your
> L72: Slurm-web is developed and maintained by Rackslab,

## 星数曲线

```mermaid
xychart-beta
    title "rackslab/Slurm-web 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 613 --> 626
    line [614, 616, 617, 618, 619, 617, 619, 620, 621, 622, 625, 625]
```

2026-11-12 614 → 2026-12-11 625（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7546ecda2105` · [字段定义](../../DATASET.md)*
