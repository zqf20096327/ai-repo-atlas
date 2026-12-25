# gitmoot/gitmoot

⭐ 24 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gitmoot/gitmoot) · [官网](https://gitmoot.io/) · 个人维护

**本地运行多个 AI 编码代理的团队式编排工具**

gitmoot 以静态二进制在本地运行一组编码代理：为每个代理会话分配席位（角色、父级、仓库范围、合并权限），在席位间传递持久消息与指令，并将拉取请求交给另一代理按确切 head commit 做独立评审，评审结论落地前挂起合并。依赖 omp 运行评审，需本机已认证的 gh CLI；数据存于单个 SQLite 文件，无托管控制平面。文档以打包的 Agent Skill（SKILL.md 与 CLI 参考）为唯一参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 席位机制：角色、仓库范围与合并权限绑定
- 交叉评审：PR 发给不同评审者并锁定确切 commit
- 本地运行：单个静态二进制加 SQLite 文件，无托管控制平面
- 以守护进程轮询 GitHub，复用用户的 gh 认证

## 适用场景

- 让多个 AI 编码代理像团队一样分工协作开发同一仓库
- 要求 PR 必须经过独立代理评审后才能合并
- 不依赖托管服务、在本地机器管理代理编排流程

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L6: Gitmoot runs a fleet of coding agents like a team. It gives each agent session
> L10: holding the merge until the verdict lands. It runs on your machine: one static
> L16: - **omp is required.** Reviews run on omp; the `shell` runtime exists for

## 星数曲线

```mermaid
xychart-beta
    title "gitmoot/gitmoot 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ba84847499b3` · [字段定义](../../DATASET.md)*
