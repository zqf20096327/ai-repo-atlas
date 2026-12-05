# milvus-io/pymilvus

⭐ 1,427 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/milvus-io/pymilvus) · 组织维护

**Milvus 向量数据库的官方 Python SDK**

PyMilvus 是 Milvus 向量数据库的 Python SDK，提供同步与异步客户端（MilvusClient/AsyncMilvusClient），支持 gRPC 压缩、bulk_writer 与 milvus-model 扩展模块。README 给出各 Milvus 服务器版本与 SDK 版本的兼容对照表，支持 Python 3.9+，通过 pip 安装，开发版以 rc 包形式发布到 Test PyPI。贡献者部分说明使用 uv、pre-commit 与 make 目标进行子模块管理、proto 生成、代码风格检查与测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供同步 MilvusClient 与 AsyncMilvusClient 两类客户端
- 支持 gRPC 消息 gzip 压缩配置（拒绝 DEFLATE）
- 可选扩展：milvus-model 与 bulk_writer
- 给出 Milvus 1.0–3.0 各版本兼容对照表

## 适用场景

- 在 Python 应用中读写和检索 Milvus 向量数据库
- 批量导入数据（bulk_writer）到 Milvus
- 参与 PyMilvus 源码开发与测试

## 场景标签

 · 领域:向量数据库/数据基础设施

## 证据(README 行号)

> L12: Python SDK for Milvus. To contribute code to this project, please read our contribution guidelines first. If you ha
> L126: client = MilvusClient(uri="http://localhost:19530", grpc_compression="gzip")

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/pymilvus 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-05"]
    y-axis "stars" 1419 --> 1428
    line [1422, 1420, 1424, 1425, 1424, 1426, 1427, 1425, 1427, 1426, 1427, 1427]
```

2026-11-02 1,422 → 2026-12-05 1,427（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `73937014dd74` · [字段定义](../../DATASET.md)*
