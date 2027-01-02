# skegdb/skeg

⭐ 54 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/skegdb/skeg) · [官网](https://skegdb.com) · 个人维护

**面向多租户高密度部署的内存高效向量数据库**

Skeg 是一个运行在单进程内的开源向量数据库与键值存储，支持向量插入、元数据附加与近似最近邻检索，单实例内可实现租户数据隔离。采用磁盘索引存储全精度向量，检索时用紧凑向量编码筛选候选并从磁盘回读重排。兼容 Redis 客户端协议（键值命令与 SKEG.* 向量命令子集）。提供 macOS/Linux 二进制包、Cargo 安装与 Docker 镜像；默认本地演示无鉴权，网络部署需配置租户认证并通过代理终止 TLS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程内多租户数据隔离与租户级认证
- 磁盘索引 + 紧凑向量编码检索 + 回读重排的存储设计
- 兼容 Redis 客户端协议的命令子集
- 提供二进制归档、Cargo 与 Docker 三种部署途径

## 适用场景

- 为文档嵌入检索搭建支持元数据过滤的向量后端
- 多个租户共用一套向量检索服务且数据需隔离
- 在内存受限环境下以磁盘索引承载高密度向量

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: Skeg is an open-source vector database and key-value store that runs in one
> L21: Use a Redis client for the supported key-value commands and the `SKEG.*`

## 星数曲线

```mermaid
xychart-beta
    title "skegdb/skeg 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 50 --> 55
    line [51, 52, 54, 53, 54, 54]
```

2026-12-03 51 → 2027-01-02 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b7a8b6a09a08` · [字段定义](../../DATASET.md)*
