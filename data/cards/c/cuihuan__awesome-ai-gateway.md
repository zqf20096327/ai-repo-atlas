# cuihuan/awesome-ai-gateway

⭐ 173 · Python · CC0-1.0 · 推送 2026-12-29 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护

**325+ AI/LLM 网关选型决策清单：决策树+成本基准+手册**

以决策树组织 325+ 个 AI/LLM 网关的选型清单，按路由、成本、可观测性、合规、缓存、K8s、MCP 等需求分类，区分托管与自托管开源方案；所有成本数字由带单元测试的脚本从公开定价数据计算，stars 经 CI 每日刷新，每条声明附日期化证据，披露 CVE 与归档项目。附九章手册讲解网关工作原理与失效模式，提供 CC0 许可的机器可读 API 与在线站点。声明无厂商赞助与推广链接。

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

- 325+ 网关的决策树，按需求（路由/成本/合规/MCP 等）分类推荐
- 可复现成本基准：单元测试脚本计算，含 42x-55x 模型成本差数据
- 数据留存、SSO 税矩阵与 MCP 网关跟踪
- 独立实测各网关自身延迟开销（如 0.22ms–6.62ms/请求）

## 适用场景

- 为新项目挑选合适的 LLM 网关方案
- 评估自托管网关（LiteLLM/Bifrost 等）的延迟与功能取舍
- 审计网关的数据留存与提示词可见性政策
- 排查 Claude Code 等编码代理经网关路由的兼容性问题

## 场景标签

`模型网关` `精选清单` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 325+ gateways, 
> L20:  How this list works, in four steps: pick by requirement (routing, cost, observability, compliance, supply-chain, c
> L59: > **Why this matters:** the same task can cost **up to ~55× more** depending on the model behind your gateway (2026

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-26", "2026-12-30"]
    y-axis "stars" 162 --> 174
    line [163, 164, 165, 168, 169, 170, 171, 172, 173, 173]
```

2026-12-01 163 → 2026-12-30 173（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f964d252f544` · [字段定义](../../DATASET.md)*
