# cuihuan/awesome-ai-gateway

⭐ 174 · Python · CC0-1.0 · 推送 2027-01-01 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**为工程团队提供的 AI/LLM 网关选型决策清单**

以决策树和证据表形式组织的 325+ AI/LLM 网关目录：按路由、成本、可观测性、合规、缓存、K8s、MCP 等需求给出首选项；对每个成本数字提供可复现脚本与注明日期的证据，并用 CI 每日刷新 star 数据；附九章手册讲解网关工作机制与失效模式（协议兼容、路由、可观测性、缓存经济、计费、MCP 网关等），并提供 CC0 许可的机器可读 API 与快照新鲜度检查。覆盖托管类（OpenRouter、Cloudflare 等）与自托管开源类（LiteLLM、Bifrost 等）。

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

- 325+ 网关的决策树，按需求分支给出默认推荐
- 可复现成本基准：脚本计算、单元测试、注明日期证据
- 数据留存与 SSO 税矩阵、MCP 网关追踪
- 九章手册解释网关工作与失效机制，CC0 机器可读 API

## 适用场景

- 为团队快速挑选一个 AI 网关并核对成本数字
- 评估自托管与托管网关之间的取舍
- 了解网关在路由、缓存、计费上的工作机制与风险
- 审查现有网关是否破坏提示缓存或 Claude Code 兼容性

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 325+ gateways, 
> L26:  Decision tree: which AI gateway should you use? Hosted (OpenRouter, Vercel, Cloudflare, Bedrock, Azure, Vertex, Po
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c1dbc3a797ca` · [字段定义](../../DATASET.md)*
