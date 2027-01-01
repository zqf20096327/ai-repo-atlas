# integrallis/models

⭐ 14 · Java · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/integrallis/models) · [官网](https://integrallis.github.io/models/) · 组织维护

**面向 Java 应用的进程内小型语言模型推理库**

Java 25 的进程内推理库：读取 GGUF、Safetensors、CACT 与 ONNX 工件，在 JVM 内完成分词、层执行、KV 缓存与采样流式输出，无需 Python、独立模型服务器或网络请求。默认在 CPU 上经 Vector API 执行全部内核，可选 backend-cuda 在 NVIDIA GPU 上运行部分内核，backend-native 以 FFM 替换少量 Rust 内核；支持文本生成、嵌入、重排、工具调用、LLaVA 图像输入与文本转语音。需 JDK 25+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程内推理：不依赖 Python、模型服务器或网络请求
- 读取 GGUF/Safetensors/CACT/ONNX 四类工件，支持多种量化张量类型
- LangChain4j 与 Spring AI 集成及 schema 约束的工具调用
- 嵌入、交叉编码器重排、LLaVA 图像输入与进程内文本转语音

## 适用场景

- 在 Java 应用内直接生成文本而不引入外部推理服务
- 为 LangChain4j/Spring AI 应用提供本地模型后端
- 在 JVM 内计算文本嵌入与重排
- 在 Apple Silicon 上接入系统自带模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: Models is an in-process inference library for Java applications. It loads an
> L31: tokens. Models implements that pipeline on Java 25 and uses the Vector API for
> L122: |Llama|`llama`|text generation|GGUF|

## 星数曲线

```mermaid
xychart-beta
    title "integrallis/models 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `328029a1c4e1` · [字段定义](../../DATASET.md)*
