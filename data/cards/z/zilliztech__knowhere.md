# zilliztech/knowhere

⭐ 398 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zilliztech/knowhere) · [官网](https://github.com/milvus-io/milvus) · 组织维护

**Milvus 内部向量检索核心库：提供近邻搜索索引实现**

C++ 编写的向量搜索引擎，作为 Milvus 的内部核心组件；README 面向需要修改 Knowhere 源码的贡献者，提供从源码构建与单元测试的完整指引。依赖通过 scripts/install_deps.sh 安装，顶层 Makefile 统一构建入口，使用 Conan 管理依赖与编译器配置，支持 gcc/clang 多版本编译矩阵。GPU 构建默认关闭，启用需 CUDA 13.2 工具链（由脚本在 Ubuntu 上自动安装）。另提供 Python wheel、C ABI 与 Java 11 JNI 绑定。仅在 Milvus 内使用时建议直接构建 Milvus 主项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++ 向量搜索引擎，集成 FAISS、HNSW、DiskANN 索引
- Conan + Makefile 统一构建，gcc 12-16 / clang 19-23 编译矩阵
- 可选 GPU 支持（Cardinal/cuVS，CUDA 13.2）
- 提供 Python wheel、C ABI 与 Java 11 JNI 绑定

## 适用场景

- 参与或修改 Knowhere 源码并本地编译验证
- 在 Milvus 项目内隐式构建向量检索核心
- 通过 Python/C/Java 绑定调用索引与暴力搜索接口

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: Knowhere is written in C++. It is an independent project that act as Milvus's internal core.
> L11: If you wish to only use Knowhere within Milvus without changing any of the Knowhere source code, we suggest that yo

## 星数曲线

```mermaid
xychart-beta
    title "zilliztech/knowhere 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-16", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 394 --> 399
    line [395, 396, 397, 396, 398, 398]
```

2026-12-02 395 → 2027-01-01 398（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4a753e923d6f` · [字段定义](../../DATASET.md)*
