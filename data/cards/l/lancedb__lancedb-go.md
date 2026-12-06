# lancedb/lancedb-go

⭐ 63 · Go · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/lancedb/lancedb-go) · 组织维护

**LanceDB 的纯 Go SDK：让 Go 开发者操作 LanceDB 向量数据库**

LanceDB 的 Go 语言 SDK，运行时加载已发布的 lancedb-c 共享库，消费者无需 Rust 工具链、C 编译器或 CGO 构建。原生库以编译期伴随模块形式分发，首次 Connect 校验并解压到用户缓存，运行期不联网下载，离线可用。提供向量查询、全文检索、merge insert、schema evolution、time travel、索引管理等接口，查询结果以 Apache Arrow Go v17 类型返回，支持 S3/DynamoDB 云存储选项与 SQL 谓词方言。要求 Go 1.21+ 与 glibc 2.35+，不支持 Intel macOS。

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

- 运行时加载预编译 lancedb-c 库，无需 Rust 工具链与 CGO
- 原生库以 Go 模块分发，go get 后可完全离线运行
- 向量查询、全文检索、merge insert、time travel、schema evolution 等接口
- 支持 S3 及 s3+ddb 云存储选项与 SQL 谓词方言

## 适用场景

- 在 Go 服务中读写 LanceDB 向量数据库
- 构建向量与全文混合检索应用
- 通过 S3/DynamoDB 后端管理云端数据集

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Pure Go bindings for LanceDB. The SDK
> L4: loads the published `lancedb-c` shared library at runtime, so consumers need no
> L88: `contracts.ITableVectorQuery` provides `VectorQuery`, and
> L93: See docs/api-guide.md for complete programs covering

## 星数曲线

```mermaid
xychart-beta
    title "lancedb/lancedb-go 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-12-03", "2026-12-06"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-11-06 62 → 2026-12-06 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7775386a430a` · [字段定义](../../DATASET.md)*
