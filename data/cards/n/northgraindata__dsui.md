# northgraindata/dsui

⭐ 72 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/northgraindata/dsui) · [官网](https://dsui.northgraindata.com) · 组织维护

**数据栈的统一控制面板：一处连接并运维多个数据工具**

DSUI 通过适配器把 Apache Airflow、dbt、PostgreSQL、ClickHouse、S3/MinIO、DuckDB 等数据服务接入同一工作区，提供跨服务的状态检查、查询执行与故障排查操作；内置 AI 助手可在已连接服务间做跨服务调查，模型后端由用户配置。平台可用插件与 TypeScript Adapter/Plugin SDK 扩展，支持 npx 本地运行、Docker Compose 部署与官方容器自托管，另有托管版 DSUI Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 适配器机制连接 Airflow/dbt/PostgreSQL/ClickHouse/S3/DuckDB
- AI 助手基于适配器暴露的能力跨服务调查问题
- TypeScript Adapter SDK 与 Plugin SDK 构建自定义集成
- Agent Skills 可安装到 Claude Code/Cursor 等编码代理

## 适用场景

- 在一个工作区里检查失败的 DAG 与 dbt 任务
- 跨多个数据服务查询表结构和排查服务健康状态
- 用 Docker Compose 自托管统一数据运维面板

## 场景标签

 · 领域:数据工程/基础设施运维

## 证据(README 行号)

> L1: DSUI - The AI-native control plane for your data stack.
> L17: Connect tools through adapters, run service operations, and use the AI assistant to work across your connected stac
> L22: DSUI is the one workspace you keep open for the everyday operations across all of them:

## 星数曲线

```mermaid
xychart-beta
    title "northgraindata/dsui 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-21", "2026-12-26"]
    y-axis "stars" 34 --> 75
    line [37, 38, 39, 45, 57, 61, 66, 68, 69, 70, 71, 72]
```

2026-11-27 37 → 2026-12-26 72（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2c5af7686fa6` · [字段定义](../../DATASET.md)*
