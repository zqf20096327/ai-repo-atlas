# cuihuan/awesome-ai-gateway

⭐ 164 · Python · CC0-1.0 · 推送 2026-12-04 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**AI 网关选型清单：280+ 网关的决策树与可复现成本基准**

面向需要在多个 LLM 服务间做路由、成本与合规取舍的工程师的 awesome 清单：以决策树组织 280+ 个托管与自托管 AI 网关，按成本、可观测性、合规、缓存等需求给出推荐；配套九章手册讲解网关的工作机制与失效模式；成本数据由带单元测试的脚本从公开定价数据计算，附标注日期的证据；CC0 许可、双语、声明无厂商赞助与联盟链接。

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

- 280+ AI 网关的决策树与分场景快速推荐
- 九章手册讲解网关路由、缓存、计费、故障转移机制
- 成本基准由带单元测试的脚本计算，数字可自行验证
- 含网关延迟独立测量与协议兼容性测试数据

## 适用场景

- 为项目挑选一个 AI 网关并理解取舍依据
- 降低多模型调用的成本并核验计费数字
- 评估网关对 Claude Code 等编码代理的兼容性
- 审计现有网关的缓存折扣与提示词数据保留策略

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L26:  Decision tree: which AI gateway should you use? Hosted (OpenRouter, Vercel, Cloudflare, Bedrock, Azure, Vertex, Po
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 134 --> 166
    line [145, 136, 148, 154, 156, 157, 158, 157, 158, 160, 161, 162, 163, 164, 164]
```

2026-11-02 145 → 2026-12-05 164（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `bac0bae90374` · [字段定义](../../DATASET.md)*
