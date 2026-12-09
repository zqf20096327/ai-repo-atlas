# wzdnzd/harvester

⭐ 610 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/wzdnzd/harvester) · [官网](https://github.com/wzdnzd/harvester) · 个人维护 · 中文 README

**面向 GitHub 与网络空间数据源的通用采集框架，以 AI 服务密钥发现为例**

分层架构的通用数据采集框架：CLI 入口 + YAML 配置，以插件化流水线（Search/Gather/Check/Inspect 四阶段）从 GitHub API 与网页抓取信息，内置正则解析、查询枚举优化、令牌桶限速、凭证轮换、NDJSON 分片存储与快照恢复。当前实现聚焦 AI 服务商密钥的发现与有效性验证，FOFA、Shodan 等数据源处于规划状态。面向安全研究与数据采集场景的开发者，需 Python 3.10+，从源码安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段流水线：搜索、抓取、密钥验证、能力探测
- 基于正则解析与数学枚举策略的查询优化引擎
- 令牌桶限速、凭证轮换与 API key 脱敏日志
- NDJSON 分片、快照备份与任务恢复机制

## 适用场景

- 扫描 GitHub 上暴露的 AI 服务密钥并验证其有效性
- 为新的网络空间测绘数据源开发插件接入采集流水线
- 大规模抓取并结构化存储 GitHub 代码与接口信息

## 场景标签

`网页抓取` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L5: A universal, adaptive data acquisition framework designed for comprehensive information acquisition from multiple so
> L185: ### 🔍 Current Implementation (AI Service Discovery)

## 星数曲线

```mermaid
xychart-beta
    title "wzdnzd/harvester 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 608 --> 613
    line [610, 611, 612, 611, 610, 609, 610, 610]
```

2026-11-10 610 → 2026-12-09 610（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `de5726454601` · [字段定义](../../DATASET.md)*
