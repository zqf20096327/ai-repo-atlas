# cuihuan/awesome-ai-gateway

⭐ 162 · HTML · CC0-1.0 · 推送 2026-11-28 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**AI 网关选型决策清单：240+ 网关按成本/合规对比**

一个 awesome 类 AI 网关策展清单，收录 240+ 个网关（托管与自托管开源），提供决策树按路由、成本、可观测性、合规、缓存、K8s、MCP/agent 等需求选取型入口。配套 8 章手册讲解网关工作机制与失效模式，附可复现成本基准脚本与逐条带日期的证据链接，并跟踪 2026 年行业整合事件（归档、收购）。声明无厂商赞助、无联盟链接，采用 CC0 许可，提供英文与简体中文双语版本。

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

- 240+ 网关的决策树与五轴评分
- 可复现成本基准，脚本开源且经单元测试
- 8 章手册讲解网关工作与失效机制
- 每日 CI 刷新 stars 数据，证据带日期

## 适用场景

- 为零运维访问多模型挑一个托管网关
- 自托管场景下对比 LiteLLM/Bifrost 等开源网关
- 了解各家网关对提示词的留存与训练政策
- 学习网关的路由、缓存与计量机制

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 240+ gateways, 
> L22:  How this list works, in four steps: pick by requirement (routing, cost, observability, compliance, supply-chain, c
> L61: > **Why this matters:** the same task can cost **100× more** depending on the model behind your gateway. An **AI ga

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 16 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 134 --> 164
    line [137, 139, 141, 143, 145, 136, 148, 154, 156, 157, 158, 157, 158, 160, 161, 162]
```

2026-10-27 137 → 2026-11-29 162（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a331996db963` · [字段定义](../../DATASET.md)*
