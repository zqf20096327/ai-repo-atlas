# cuihuan/awesome-ai-gateway

⭐ 171 · Python · CC0-1.0 · 推送 2026-12-19 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**280+ AI 网关选型清单：决策树+手册+可复现基准**

以清单形式组织 280+ 个 AI 网关项目的目录：提供按路由、成本、合规、缓存、K8s、MCP 等需求分支的决策树，附 9 章 online 手册讲解网关的工作与失效机制（协议兼容、故障转移、缓存经济学、计量计费），并用单元测试脚本从公开价格数据计算成本、以 CI 每日刷新 stars 数据，为每个结论附带带日期的证据。双语（英文/简体中文），CC0 许可，声明无厂商赞助与推广链接。面向需要在托管与自托管网关之间选型的工程师。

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

- 280+ 网关的决策树，按成本/合规/自托管等需求分支
- 9 章手册讲解网关工作与失效机制，全部章节已上线
- 成本表由单元测试脚本从公开价格数据计算，stars 经 CI 每日刷新
- 独立实测各网关延迟（Bifrost 0.57 ms vs LiteLLM 6.62 ms 等）

## 适用场景

- 选型 AI 网关时按需求和信任等级快速筛选
- 想理解网关在协议转换、故障转移、缓存上的真实行为
- 核算不同模型/网关下同一任务的 token 成本差异
- 对已部署的网关做延迟与协议保真的自测

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L59: > **Why this matters:** the same task can cost **up to ~55× more** depending on the model behind your gateway (2026
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-20"]
    y-axis "stars" 156 --> 172
    line [157, 158, 160, 161, 162, 163, 164, 165, 168, 169, 170, 171, 171]
```

2026-11-21 157 → 2026-12-20 171（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `32608c95bb18` · [字段定义](../../DATASET.md)*
