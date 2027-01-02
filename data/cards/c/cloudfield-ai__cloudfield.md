# cloudfield-ai/cloudfield

⭐ 21 · Go · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/cloudfield-ai/cloudfield) · [官网](https://cloudfield.ai) · 组织维护

**团队自托管的云端编码 Agent 运行时与多人协作控制器**

用 Go 编写的可自托管服务端+客户端：把编码 Agent 从个人笔记本迁移到自己拥有的 Linux 服务器上运行，每个会话在独立虚拟机与 git 分支中执行，关闭笔记本后任务继续。多人可共享同一服务器，按工作区权限查看或接管会话；提供会话级登录管理、团队记忆便签与仪表盘助手，支持从笔记本、手机或桌面应用经 SSH/tailnet/边缘节点连接。状态为 beta，许可 GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个会话独立虚拟机与 git 分支，可拉取审查或让 Agent 推送 PR
- 多人共享一台服务器，工作区权限控制查看与接管
- Agent 在服务器持续运行，关闭本地设备不中断
- 成员自带 provider 登录，达到用量上限时会话保持登录

## 适用场景

- 团队共享一台服务器托管各自长时间运行的编码 Agent
- 在家用服务器或闲置 PC 上运行 Agent，用手机或笔记本远程控制
- 通过共享会话与权限分工实现多人协作式 Agent 工程管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Cloudfield is a self-hostable development environment for long-running AI coding agents. Your team can work togethe
> L35: Cloudfield runs your agents on hardware you own,
> L43: - Each **session**, one agent working on one task, has its own virtual

## 星数曲线

```mermaid
xychart-beta
    title "cloudfield-ai/cloudfield 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-31 21 → 2027-01-02 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f566fc47733e` · [字段定义](../../DATASET.md)*
