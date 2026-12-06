# edwardcapriolo/reckoning

⭐ 51 · Java · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/edwardcapriolo/reckoning) · 个人维护

**面向 Java 开发者的本地 LLM 推理引擎，支持生成/嵌入/分类**

用 Java 实现的 LLM 推理引擎，支持文本生成、分词、嵌入计算与文本分类，可加载 gemma2、llama、mistral、mixtral、qwen2/qwen3、granite 等架构的量化模型。以三种方式使用：作为库嵌入应用（ml-ops）、通过 HTTP 服务暴露 chat/completions 与 embedding 接口（提供 Docker 镜像与源码构建）、以及驱动 vibrant-maven-plugin 与 reckoning-nanocode 终端编码 agent 等集成面。性能路径包括 safetensors 加载、Project Panama 向量运算、JNI 原生 SIMD、WebGPU/Dawn 输出投影与 JQ4 Q4 量化格式；大模型需较快磁盘与充足内存（4GB–100GB 磁盘占用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持生成、嵌入、文本分类三类推理及 LoRA/PEFT 适配器（文档记载中）
- HTTP 接口提供 /chat/completions、流式输出、工具调用与 guided JSON/regex 解码
- 多级张量引擎：纯 Java 循环、Panama SIMD、JNI 原生 SIMD、WebGPU/Dawn GPU 投影
- 自动从 Hugging Face 下载模型，支持 Docker 部署与张量并行

## 适用场景

- 在 Java 应用内嵌小型量化模型做本地推理
- 用本地 HTTP 服务替代远程 chat/completions 接口
- 为语义搜索、RAG、代码理解生成嵌入向量
- Spring AI 场景下的 Java 本地原型实验

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Reckoning is a Java inference engine, capable of generating text, tokenizing input, computing embeddings, and more.
> L123: #### HTTP enabled inference engine (inference as a service)
> L55: - No-black-box AI for Spring developers Positions Reckoning with Spring AI for Java-first local prototyping

## 星数曲线

```mermaid
xychart-beta
    title "edwardcapriolo/reckoning 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-23", "2026-11-27", "2026-12-06"]
    y-axis "stars" 43 --> 52
    line [44, 45, 50, 51, 51]
```

2026-11-10 44 → 2026-12-06 51（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8a7c63c7f208` · [字段定义](../../DATASET.md)*
