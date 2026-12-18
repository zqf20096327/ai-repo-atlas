# milvus-io/milvus-sdk-cpp

⭐ 54 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/milvus-io/milvus-sdk-cpp) · 组织维护

**Milvus 向量数据库的 C++ 客户端 SDK**

为 Milvus 提供的 C++ 客户端开发包，支持连接 Milvus 服务器、创建集合、插入数据、加载与搜索等操作。提供 V1（维护模式）与 MilvusClientV2 两套 API，推荐新应用使用 V2。通过 CMake 或 Conan 2 构建安装，支持 gRPC 消息 gzip 压缩，附带从入门到进阶的 8 个独立教程项目与多个可运行示例，并给出 SDK 版本与 Milvus 各发行版的兼容对照表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MilvusClientV2 请求/响应式 API，V1 API 保留兼容并处于维护模式
- 源码构建（CMake/Conan 2）与 make install 安装
- gRPC 出站消息 gzip 压缩支持
- 8 个独立 CMake/Conan 教程项目与 v2 示例集

## 适用场景

- 在 C++ 应用中连接 Milvus 进行向量数据写入与检索
- 从源码构建并集成 SDK 到现有 CMake/Conan 项目
- 按教程学习集合、Schema、索引与 DML/DQL 操作

## 场景标签

 · 领域:数据库/向量检索基础设施

## 证据(README 行号)

> L1: # Milvus C++ SDK
> L6: The C++ SDK for Milvus.
> L99: New applications should use `MilvusClientV2`, which provides the current request/response-style

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-cpp 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-16", "2026-12-18"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-11-19 53 → 2026-12-18 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bdee87a1ba9b` · [字段定义](../../DATASET.md)*
