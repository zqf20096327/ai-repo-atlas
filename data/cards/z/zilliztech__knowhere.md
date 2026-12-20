# zilliztech/knowhere

⭐ 397 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/zilliztech/knowhere) · [官网](https://github.com/milvus-io/milvus) · 组织维护

**Milvus 内部核心向量检索引擎，面向开发者从源码构建**

Knowhere 是以 C++ 编写的向量检索引擎，作为 Milvus 的内部核心（L7）。README 面向构建与测试该库的开发者：提供 install_deps.sh 依赖安装脚本、顶层 Makefile 统一构建接口、Conan 编译器配置说明与单元测试运行方式。GPU 支持默认关闭，可通过 WITH_GPU/WITH_CUVS 启用 CUDA 13.2 的 Cardinal 或 cuVS 后端（L39-L48）。另提供 Python wheel 打包（make wheel 后 pip 安装）以及可选的 C ABI 与 Java 11 JNI 绑定（L165-L166），并含 SiftMax 文档检索索引的构建与搜索用法说明。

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

- C++ 编写的向量检索引擎，作为 Milvus 内部核心
- 支持 FAISS/HNSW/DiskANN 等索引集成（主题标签）
- GPU 支持默认关闭，可启用 Cardinal 或 cuVS（CUDA 13.2）
- 提供 Python wheel 及可选 C ABI / Java 11 JNI 绑定

## 适用场景

- 在 Milvus 中定制或修改向量索引核心
- 以库形式集成向量最近邻检索能力
- 构建 GPU 加速的向量索引（Cardinal/cuVS）

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: Knowhere is written in C++. It is an independent project that act as Milvus's internal core.
> L39: GPU support is disabled by default, including with `WITH_CARDINAL=True`.
> L147: ## Python Wheel

## 星数曲线

```mermaid
xychart-beta
    title "zilliztech/knowhere 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-10", "2026-12-16", "2026-12-20"]
    y-axis "stars" 393 --> 398
    line [394, 395, 396, 397, 397]
```

2026-11-21 394 → 2026-12-20 397（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `544725eca80c` · [字段定义](../../DATASET.md)*
