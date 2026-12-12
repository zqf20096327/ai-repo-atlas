# skegdb/skeg

⭐ 54 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/skegdb/skeg) · [官网](https://skegdb.com) · 组织维护

**多租户向量数据库：为 RAG 检索提供省内存的向量存储**

以单进程运行的开源向量数据库兼键值存储：用户提供向量并可为每条附加元数据，支持相似段落检索并按语言/类别过滤，单部署内实现租户数据隔离。磁盘索引存全精度向量，检索用紧凑向量编码召回候选后从磁盘读取原向量重排，图搜索为近似算法。兼容 Redis 客户端协议的命令子集（键值命令加 SKEG.* 向量命令），提供二进制包、Cargo 安装与 Docker 镜像，默认无认证，网络部署需按安全章节配置租户认证与 TLS。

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

- 磁盘索引+紧凑编码召回+原向量重排的混合检索机制
- 单部署多租户数据隔离与租户认证
- Redis 客户端兼容的支持命令子集
- 提供 macOS/Linux 二进制、Cargo 与 Docker 安装

## 适用场景

- 为文档嵌入检索搭建带元数据过滤的向量后端
- 单机高密度部署中为多租户隔离向量数据
- 用现有 Redis 客户端接入向量检索能力

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: Skeg is an open-source vector database and key-value store that runs in one
> L14: results to a language or category. A single deployment can keep each tenant's

## 星数曲线

```mermaid
xychart-beta
    title "skegdb/skeg 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12"]
    y-axis "stars" 34 --> 55
    line [35, 37, 38, 45, 51, 52, 54, 54]
```

2026-11-13 35 → 2026-12-12 54（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `87381ba4735b` · [字段定义](../../DATASET.md)*
