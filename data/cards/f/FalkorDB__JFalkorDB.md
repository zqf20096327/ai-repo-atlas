# FalkorDB/JFalkorDB

⭐ 23 · Java · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/FalkorDB/JFalkorDB) · [官网](https://www.falkordb.com/) · 组织维护

**FalkorDB 图数据库的官方 Java 客户端库**

以 Maven 依赖形式发布的 FalkorDB Java 客户端：提供图查询、pipeline 与事务封装、环境变量驱动的连接配置（FALKORDB_URL/HOST/PORT/Sentinel 变量）、Redis Sentinel 高可用自动发现，以及 Redis Cluster 模式下的布局学习、MOVED/ASK 重定向跟随与跨主节点命令分发。支持 RESP3 协议与独立 Sentinel 凭据。0.17/0.18 版本迁移指南列出了被弃用并在 0.18.0 移除的旧 pipeline/transaction API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Maven Central 发布，提供官方 Release 与 Snapshot 仓库
- 环境变量解析连接配置（Sentinel/URI/host+port 多级回退）
- Redis Sentinel 与 Cluster 自动探测、故障转移与重定向跟随
- pipeline/transaction 队列图命令与其他 Redis 命令

## 适用场景

- 在 Java 服务中读写 FalkorDB 图数据
- 通过 Sentinel 部署实现主节点故障自动切换
- 在 Redis Cluster 上按哈希槽管理多图

## 场景标签

 · 领域:数据库/开发工具

## 证据(README 行号)

> L12: # JFalkorDB
> L16: FalkorDB Java client
> L14: Try Free

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/JFalkorDB 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7b792c65f3a8` · [字段定义](../../DATASET.md)*
