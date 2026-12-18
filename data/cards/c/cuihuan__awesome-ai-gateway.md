# cuihuan/awesome-ai-gateway

⭐ 171 · Python · CC0-1.0 · 推送 2026-12-17 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**为开发者提供 280+ AI 网关的选型决策树与手册**

AI 网关选型清单：以决策树覆盖 280+ 网关（托管型如 OpenRouter/Vercel/Cloudflare，自托管开源如 LiteLLM/Bifrost/new-api/Kong/Higress），按成本、路由、合规、可观测性等需求给出一键式推荐，附五轴评分与可复现的成本基准脚本。配 9 章手册讲解网关的工作机制与失败模式（协议转换、缓存经济、计量、故障转移）。声明无厂商赞助、无返利链接、CC0 许可，中英双语，CI 每日刷新星标数据。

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

- 280+ AI 网关的决策树与按需求快速推荐
- 可复现成本基准：由单元测试脚本从公开定价计算
- 9 章手册讲解网关机制与失败模式（附来源与日期）
- 中英双语，CC0 许可，CI 每日刷新数据

## 适用场景

- 为多模型接入选择托管或自托管网关
- 评估网关引入的延迟、协议兼容与缓存折扣损失
- 控制 Claude Code / Cursor 等编码代理的模型调用成本
- 审计网关的数据保留与提示词可见性策略

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L20:  How this list works, in four steps: pick by requirement (routing, cost, observability, compliance, supply-chain, c
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 156 --> 172
    line [158, 157, 158, 160, 161, 162, 163, 164, 165, 168, 169, 170, 171, 171]
```

2026-11-19 158 → 2026-12-18 171（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a2f4ec346ace` · [字段定义](../../DATASET.md)*
