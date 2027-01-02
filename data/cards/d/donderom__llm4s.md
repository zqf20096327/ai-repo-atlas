# donderom/llm4s

⭐ 68 · Scala · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/donderom/llm4s) · 个人维护

**给 Scala 3 开发者的 llama.cpp 本地 LLM 绑定库**

基于 Slinc（JDK 外部函数接口）封装 llama.cpp 的 Scala 3 实验性绑定库，发布于 Maven Central。提供补全（流式输出）与文本嵌入两类 API，通过 ModelParams/LlmParams/EmbeddingParams 三个入口配置模型参数。版本号后缀对应所支持的 llama.cpp release。要求 Scala 3.3.0 与 JDK 17/19，JDK 17 需启用 incubator 的 foreign 模块与本地访问标志；README 附带三个 scala-cli 自包含示例（Llama 3、gpt-oss、Qwen3.8）。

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

- 通过 Slinc 绑定 llama.cpp，提供补全与嵌入两类 API
- 补全支持流式输出（边生成边打印）
- 版本号后缀标注支持的 llama.cpp release，含旧版兼容对照表
- 提供 scala-cli 自包含示例（Llama 3 / gpt-oss / Qwen3.8）

## 适用场景

- 在 Scala/JVM 项目中调用本地 llama.cpp 模型做文本补全
- 在 Scala 应用中生成文本嵌入
- 按示例配置参数运行 Llama 3 / Qwen3.8 等模型

## 场景标签

`推理引擎` · 领域:训练与推理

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `defadb4c8cdb` · [字段定义](../../DATASET.md)*
