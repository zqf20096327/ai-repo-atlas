# milvus-io/milvus-sdk-cpp

⭐ 54 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/milvus-io/milvus-sdk-cpp) · 组织维护

**Milvus 向量数据库的 C++ 客户端 SDK**

面向 Milvus 向量数据库的 C++ 客户端开发包：提供 MilvusClientV2 请求/响应式 API（旧 MilvusClient 处于维护模式），支持连接管理、集合创建、插入、加载、搜索与清理等操作，支持 gRPC gzip 消息压缩。通过源码编译或 Conan 包消费，导出 CMake 包供项目集成，附带的 tutorial 目录提供从入门到进阶的 8 个独立示例工程。版本兼容表对应 Milvus 2.3 至 3.0.x 各发布线。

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

- 提供 MilvusClientV2 当前 API 与维护模式下的 MilvusClient 旧 API
- 支持 gRPC 出站消息 gzip 压缩（不支持 DEFLATE）
- 导出 CMake 包（find_package(milvus_sdk)），支持 Conan 2 管理依赖
- tutorial 目录提供 8 个独立可构建的示例工程

## 适用场景

- 在 C++ 应用中连接 Milvus 并执行向量数据的插入与搜索
- 以 Conan 或 CMake/FetchContent 方式将 SDK 集成到现有工程
- 按教程从入门到高级（RBAC、Databases）学习 SDK 用法

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L6: The C++ SDK for Milvus.
> L99: New applications should use `MilvusClientV2`, which provides the current request/response-style
> L144: that covers collection creation, insertion, loading, search, and cleanup, follow

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-cpp 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-23"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-11-24 53 → 2026-12-23 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4a47022ad4a0` · [字段定义](../../DATASET.md)*
