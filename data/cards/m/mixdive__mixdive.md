# mixdive/mixdive

⭐ 3 · Go · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/mixdive/mixdive) · [官网](https://mixdive.com) · 组织维护

**自托管产品分析服务：回答产品、客户与订单相关问题**

以 Go 编写的自托管产品分析服务，自动为每个事件生成报表（总量、日趋势、活跃客户、属性细分），为每个客户、订单、账户或工单提供独立页面；网站访问分析（访客、页面、技术）与产品事件通过同一无 cookie 的 web 标签采集。接收与处理分离：ingest 只校验并存储原始事件，处理由每分钟一次的 /api/tick 完成，报表约延迟一分钟。部署为 Docker Compose（含 MongoDB 持久卷与 Caddy HTTPS），也支持自带 MongoDB 或 Cloud Run。主题标签含 artificial-intelligence，但 README 正文未描述任何 AI 功能。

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

- 事件自动生成报表，无需预先批准跟踪计划
- 业务对象（订单/账户/工单）拥有独立页面与关联视图
- 接收与处理分离，事件计数幂等（恰好计一次）
- AGPL-3.0 全功能开源，无付费版与事件量限制

## 适用场景

- 自托管产品事件分析，数据不出内网
- 无数据团队时回答功能使用与客户活跃问题
- 同一标签统一网站访问分析与产品事件

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L74: |A VM or a laptop|`compose.yaml`: Mixdive, MongoDB with a persistent volume, Caddy for HTTPS, and a small clock ser
> L92: - **Few moving parts.** A Go server with the console embedded, and MongoDB for everything, the queue included.

## 星数曲线

```mermaid
xychart-beta
    title "mixdive/mixdive 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `3326d4acf76b` · [字段定义](../../DATASET.md)*
