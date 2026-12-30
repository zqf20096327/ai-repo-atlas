# minthcm/minthcm

⭐ 445 · PHP · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/minthcm/minthcm) · [官网](https://minthcm.org/) · 组织维护

**给中小企业和集成商的开源 HCM 人力资源管理系统**

MintHCM 是一个以 AGPL-3.0 发布的开源人力资本管理系统，覆盖员工全生命周期：招聘、入职离职、考勤、请假、绩效、组织架构、差旅报销、报表分析等 50 多个模块，提供 REST API、移动应用，可自托管或使用官方云。AI 部分核心机制是内置 MCP server（4.2.0 起）：Claude 等 MCP 客户端可在其账号权限下查询、读写记录和运行报告。薪酬模块不含在内，需外部系统对接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP server（自 4.2.0 起为核心组件），MCP 客户端可搜索、读写记录、运行报告
- 50+ 模块覆盖招聘到离职的员工全生命周期
- AGPL-3.0，无功能门槛，支持本地/云端自部署或 MintHCM Cloud
- 基于 SugarCRM CE 与 SuiteCRM 代码重建，提供 REST API 与 iOS/Android 应用

## 适用场景

- 中小企业自托管管理 HR 数据与员工生命周期
- 在自己权限体系下把 AI 助手接入 HR 数据
- 系统集成为客户实施定制化 HR 系统

## 场景标签

 · 领域:企业应用/人力资源

## 证据(README 行号)

> L18: MintHCM is a free, **AI-enabled open source HCM** (Human Capital Management) system for organizations that care abo
> L27: - 🤖 **AI-enabled today:** an MCP server is part of the core since version 4.2.0
> L35: - 🔗 **MCP server (available):** any MCP client, such as Claude, can search, count and read records, run reports, an

## 星数曲线

```mermaid
xychart-beta
    title "minthcm/minthcm 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 439 --> 446
    line [440, 441, 440, 441, 442, 441, 442, 443, 444, 445, 445]
```

2026-12-01 440 → 2026-12-30 445（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3213b977bc05` · [字段定义](../../DATASET.md)*
