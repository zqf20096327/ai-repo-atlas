# cuihuan/awesome-ai-gateway

⭐ 172 · Python · CC0-1.0 · 推送 2026-12-24 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**AI 网关选型清单：280+ 网关决策树+9章手册+可复现成本基准**

面向需要选择 AI 网关的工程师的 awesome 清单：以决策树覆盖 280+ 个网关（托管型与自托管开源型），按路由、成本、可观测性、合规、缓存等需求给出快速答案；附 9 章手册讲解网关的工作原理与失效模式（协议兼容、故障转移、缓存经济学、计量与审计）；成本数字由单元测试脚本从公开定价数据计算，stars 经 CI 每日刷新，声明无厂商赞助、无联盟链接，采用 CC0 许可，提供英文与简体中文双语版本。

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

- 280+ 网关的决策树选型，按需求（路由/成本/合规/K8s/MCP）快速匹配
- 9 章手册讲解网关原理与失效模式，含延迟实测数据
- 成本基准由开源单元测试脚本计算，可自行复现
- 双语（英文/简体中文），CC0 许可，声明无厂商资金

## 适用场景

- 为多模型接入选一个合适性价比的 AI 网关
- 自托管场景下比较 LiteLLM/Bifrost 等开源网关的开销与功能
- 了解网关如何处理协议转换、缓存、计量与提示数据留存
- 给团队的 Claude Code/Cursor 流量选择可靠路由方案

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-24"]
    y-axis "stars" 157 --> 173
    line [158, 160, 161, 162, 163, 164, 165, 168, 169, 170, 171, 172, 172]
```

2026-11-25 158 → 2026-12-24 172（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `dad0d4c4a903` · [字段定义](../../DATASET.md)*
