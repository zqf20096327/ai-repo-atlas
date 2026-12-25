# skegdb/skeg

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/skegdb/skeg) · [官网](https://skegdb.com) · 个人维护

**面向多租户 RAG 场景的内存高效向量数据库**

Skeg 是单进程运行的开源向量数据库兼键值存储：用户存入向量并附加元数据，可按语言或类别过滤检索相似文本嵌入，单个部署可为多租户隔离数据。索引将全精度向量存盘，检索时用紧凑向量编码选候选，再从磁盘读取原向量重排，图搜索为近似算法。通过 Redis 客户端使用键值命令与 SKEG.* 向量命令的兼容子集，提供压缩包、Cargo 安装与 Docker 镜像。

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

- 多租户数据隔离与租户认证（--tenant-auth/--tenant-strict）
- 磁盘存储全精度向量，检索用紧凑编码召回后从磁盘重排
- Redis 客户端兼容：键值命令加 SKEG.* 向量命令子集
- 提供 macOS/Linux/ARM64/x86-64 压缩包、Cargo 安装与 Docker 镜像

## 适用场景

- 为 RAG 应用存储和检索文档嵌入
- 单实例部署中隔离多个租户的向量数据
- 用 Redis 客户端对向量索引做插入与最近邻查询

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: Skeg is an open-source vector database and key-value store that runs in one
> L21: Use a Redis client for the supported key-value commands and the `SKEG.*`

## 星数曲线

```mermaid
xychart-beta
    title "skegdb/skeg 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-24", "2026-12-25"]
    y-axis "stars" 36 --> 55
    line [37, 38, 45, 51, 52, 54, 53, 53]
```

2026-11-26 37 → 2026-12-25 53（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5aed407276ba` · [字段定义](../../DATASET.md)*
