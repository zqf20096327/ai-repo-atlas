# cuihuan/awesome-ai-gateway

⭐ 174 · Python · CC0-1.0 · 推送 2026-12-31 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**帮工程师从 325+ 个 AI/LLM 网关中选型的决策指南清单**

收录 325+ 个 AI/LLM 网关的策展清单：提供按需求分支的决策树（路由、成本、可观测性、合规、K8s、MCP/agents 等）、带日期证据的成本基准（可由开源脚本复现）、数据留存与 SSO 矩阵、MCP 网关追踪，以及九章讲解网关工作原理与失效模式的 handbook。托管与自托管开源网关并列收录，标注信任层级与五轴评分，声明无厂商赞助、无联盟链接，内容以 CC0 发布并提供机器可读 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 325+ 个网关的决策树与按需求分类的快速答案表
- 可复现的成本基准脚本与每日刷新的 stars 快照 CI
- 数据留存/SSO 税矩阵与 MCP/agent 网关追踪
- 九章网关原理 handbook，含协议兼容性与缓存经济学

## 适用场景

- 为我的项目挑选一个托管或自托管的 LLM 网关
- 对比各网关的加价比例、延迟开销与数据留存策略
- 了解把 Claude Code/Codex 路由到其他模型时哪个网关兼容
- 学习 AI 网关的路由、缓存、计费与故障转移机制

## 场景标签

`模型网关` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 325+ gateways, 
> L59: > **Why this matters:** the same task can cost **up to ~55× more** depending on the model behind your gateway (2026
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 163 --> 175
    line [164, 165, 168, 169, 170, 171, 172, 173, 174, 174]
```

2026-12-04 164 → 2027-01-02 174（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `892de00a8515` · [字段定义](../../DATASET.md)*
