# ModelJars/modeljars

⭐ 32 · Java · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/ModelJars/modeljars) · [官网](https://modeljars.org) · 组织维护

**给 JVM 开发者的本地模型 marker JAR 目录与运行时**

社区维护的 JVM marker JAR 约定与目录：以普通 Maven/Gradle 依赖坐标声明模型，marker JAR 内嵌 registry.properties、model.json 等元数据，指向 commit-pinned 的外部权重或捆绑载荷，并带 SHA-256 校验、许可与后端兼容信息。提供自包含 GraalVM 原生 CLI（无需 JDK）用于检索目录、拉取并校验权重、生成演示程序；应用通过 JVM Runtime 加载模型执行嵌入、语音合成、对话、工具调用与重排。JVM Runtime 要求 Java 25+，GPU 加速为可选 CUDA 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- marker JAR 以 Maven/Gradle 坐标声明模型，元数据含校验和、许可与量化变体
- 自包含原生 CLI 支持目录检索、交互补全、pull 校验下载与 demo 程序生成
- 内容寻址缓存按字节大小与 SHA-256 校验权重，离线可用缓存目录
- 可选 backend-cuda 后端通过 FFM API 加载 NVIDIA 驱动并带容量门控

## 适用场景

- 在 Java 应用中以依赖方式打包和加载本地模型
- CLI 检索合格模型目录并校验来源后下载权重
- 生成 JBang 演示程序测试嵌入/对话/语音/工具调用能力

## 场景标签

 · 领域:AI 基础设施/模型分发

## 证据(README 行号)

> L5: ModelJars is a community-owned marker-JAR convention for local and remote model artifacts.
> L47: The `modeljars` CLI is a self-contained GraalVM native executable; using it does not require a JDK.
> L151: Applications use the stable JVM Runtime artifact and add one model dependency for every model they
> L168: `modeljars` exposes `modeljars-core`, Models, and both Models execution backends. Each marker

## 星数曲线

```mermaid
xychart-beta
    title "ModelJars/modeljars 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-12-05", "2026-12-06", "2026-12-11"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-12 30 → 2026-12-11 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d6c70c0b2bb5` · [字段定义](../../DATASET.md)*
