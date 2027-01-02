# donderom/llm4s

⭐ 68 · Scala · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/donderom/llm4s) · 个人维护

**Scala 3 开发者调用 llama.cpp 本地模型的绑定库**

llm4s 是 llama.cpp 的 Scala 3 绑定库，基于 Slinc 的外部函数接口封装，实验性项目。开发者通过 build.sbt 引入 Maven Central 依赖后，可在 JVM 内加载 GGUF 模型执行流式文本补全与 embeddings 生成。要求 JDK 17 或 19，并需开启 jdk.incubator.foreign 模块；版本号后缀对应支持的 llama.cpp 发布版本。提供 ModelParams/LlmParams/EmbeddingParams 三组配置入口，附三个 scala-cli 可直接运行的自包含示例（Llama 3、gpt-oss、Qwen3.8）。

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

- 封装 llama.cpp 为 Scala 3 库，支持流式补全与 embeddings
- 版本后缀对应 llama.cpp 发布版本，声明 API 兼容关系
- 提供 ModelParams、LlmParams、EmbeddingParams 三层配置入口
- 附 scala-cli 自包含示例（Llama 3 / gpt-oss / Qwen3.8）

## 适用场景

- 在 Scala/JVM 项目中调用本地 llama.cpp 模型生成文本
- 为 Scala 应用生成文本 embeddings
- 通过 scala-cli 快速试用不同模型的推荐配置

## 场景标签

 · 领域:LLM 基础设施/推理绑定

## 证据(README 行号)

> L10: *Experimental* Scala 3 bindings for llama.cpp using Slinc.
> L31: * `llama.cpp`: The version suffix refers to the latest supported `llama.cpp` release (e.g. version `0.22.0-b10273` 

## 星数曲线

```mermaid
xychart-beta
    title "donderom/llm4s 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-04 68 → 2027-01-02 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `430009120287` · [字段定义](../../DATASET.md)*
