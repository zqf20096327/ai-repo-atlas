# milvus-io/milvus-sdk-cpp

⭐ 53 · C++ · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/milvus-io/milvus-sdk-cpp) · 组织维护

**Milvus 向量数据库的 C++ 客户端 SDK**

为 Milvus 数据库提供 C++ 接入的客户端开发包，提供 MilvusClientV2 请求/响应式 API 与保留兼容的旧版 MilvusClient。以源码构建方式交付，使用 CMake 与 Conan 2 管理依赖，安装后导出 CMake 包供应用链接；仓库附带 tutorial 目录下 8 个由浅入深的独立项目示例与 examples 目录中的可运行示例，覆盖连接、建集合、插入、加载、检索等流程。要求 C++14 编译器（GCC 9.4+/Clang 5+/MSVC 2017+）、CMake 3.16+ 与 Python 3。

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

- 提供 MilvusClientV2 当前 API 与维护模式的旧版 MilvusClient API
- 支持 Conan 2 与 CMake/FetchContent 三种集成方式
- 连接级 gRPC gzip 消息压缩配置
- 8 个独立 CMake/Conan 教程项目与多个可运行示例

## 适用场景

- 在 C++ 应用中连接 Milvus 并执行向量数据的增删查
- 按教程项目学习集合、Schema、索引、DML/DQL 等操作流程
- 将 SDK 作为 Conan 包或 CMake 目标集成进现有工程

## 场景标签

 · 领域:数据库/向量检索基础设施

## 证据(README 行号)

> L6: The C++ SDK for Milvus.
> L99: New applications should use `MilvusClientV2`, which provides the current request/response-style
> L134: The following program connects to Milvus and then closes the connection:

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-cpp 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 52 --> 54
    line [53, 53]
```

2026-10-29 53 → 2026-12-01 53（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `901ff6296300` · [字段定义](../../DATASET.md)*
