# zilliztech/knowhere

⭐ 397 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/zilliztech/knowhere) · [官网](https://github.com/milvus-io/milvus) · 组织维护

**Milvus 内核中的向量检索引擎库，面向开发者构建**

Knowhere 是用 C++ 编写的独立项目，作为 Milvus 向量数据库的内部核心组件，集成 FAISS、HNSW、DiskANN 等索引实现。README 主要面向从源码构建与单元测试的开发者：提供依赖安装脚本、统一 Makefile 构建入口、可选 GPU 支持（默认关闭，通过 WITH_GPU/WITH_CUVS 启用，需 CUDA 13.2 工具链），并支持构建 Python wheel（pip 安装）以及可选的 C ABI 与 Java 11 JNI 绑定。文档以 Ubuntu/CentOS/MacOS 构建验证为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成 FAISS、HNSW、DiskANN 等向量索引实现
- 可选 GPU 支持：Cardinal GPU 与 NVIDIA cuVS，默认关闭
- 提供 Python wheel、C ABI 与 Java 11 JNI 绑定
- 统一 Makefile 构建接口，支持 gcc/clang 多编译器配置

## 适用场景

- 为 Milvus 向量数据库构建或定制底层检索内核
- 需要 GPU 加速向量索引构建与检索的场景
- 通过 Python/C/Java 绑定在其他应用中调用向量检索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: Knowhere is written in C++. It is an independent project that act as Milvus's internal core.
> L39: GPU support is disabled by default, including with `WITH_CARDINAL=True`.

## 星数曲线

```mermaid
xychart-beta
    title "zilliztech/knowhere 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 392 --> 398
    line [393, 394, 395, 396, 397, 397]
```

2026-11-19 393 → 2026-12-18 397（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `bda5a5294d32` · [字段定义](../../DATASET.md)*
