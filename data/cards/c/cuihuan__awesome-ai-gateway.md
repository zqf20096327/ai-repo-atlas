# cuihuan/awesome-ai-gateway

⭐ 171 · Python · CC0-1.0 · 推送 2026-12-15 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护

**为工程师提供 AI 网关选型清单与原理手册**

一份 awesome 类清单项目：对 280+ 个 AI 网关（托管式如 OpenRouter/Vercel/Cloudflare，自托管开源如 LiteLLM/Bifrost/new-api/Kong/Higress）按需求场景（路由、成本、可观测性、合规、缓存、K8s、MCP/agent）组织决策树，并附九章手册讲解网关工作原理与失败模式。成本数据由开源脚本计算并经 CI 每日刷新，声称无厂商赞助、CC0 许可、提供中英双语。定位为选型参考资料而非可运行软件。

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

- 280+ 网关的决策树与按需求场景的快速推荐表
- 九章在线手册讲解网关路由、缓存、计费、故障转移等机制
- 成本基准由单元测试脚本计算，stars 经 CI 每日刷新
- 中英双语、CC0 许可

## 适用场景

- 为我的项目挑选一个 AI 网关并对比成本
- 了解网关在缓存、计费、协议兼容上容易出问题的地方
- 给 Claude Code / Cursor 选一个路由到其他模型的网关

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L26:  Decision tree: which AI gateway should you use? Hosted (OpenRouter, Vercel, Cloudflare, Bedrock, Azure, Vertex, Po
> L59: > **Why this matters:** the same task can cost **up to ~55× more** depending on the model behind your gateway (2026

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 156 --> 172
    line [158, 157, 158, 160, 161, 162, 163, 164, 165, 168, 169, 170, 171, 171]
```

2026-11-18 158 → 2026-12-17 171（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `04920068bdaf` · [字段定义](../../DATASET.md)*
