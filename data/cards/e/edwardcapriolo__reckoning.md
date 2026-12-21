# edwardcapriolo/reckoning

⭐ 51 · Java · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/edwardcapriolo/reckoning) · 个人维护

**Java 版 LLM 推理引擎：生成/嵌入/分类本地推理服务**

基于 Java 的大语言模型推理引擎，提供文本生成、tokenizer、嵌入计算与文本分类能力，支持 gemma2、llama、mistral、qwen2/3、mixtral 等多种模型架构。可作为嵌入式库在应用内运行，也可通过 Docker 提供 /chat/completions 与 embeddings 的 HTTP 服务；底层结合 safetensors 加载、Project Panama 向量运算、原生 SIMD/JNI 内核与 JQ4 Q4 量化权重。面向 Java 开发者的本地推理场景；源码运行需 JDK，README 注明部分 HTTP API 为部分支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持生成、嵌入、文本分类三类推理，Java API 与回调流式输出
- HTTP 服务提供 /chat/completions 与 embeddings 接口，Docker 镜像发布到 Docker Hub
- 张量引擎分层：Panama 向量、JNI 原生 SIMD、JNI GPU（WebGPU/Dawn）、Naive 实现
- 支持 LoRA/PEFT 适配器、guided generation、KV cache（前缀缓存/磁盘后端）

## 适用场景

- 在 Java 应用内嵌小尺寸量化模型做本地推理
- 搭建本地 HTTP 推理服务供编码助手或 Maven 插件调用
- 用嵌入模型做语义搜索、检索与 RAG
- 在 CPU 上做扩散式生成等推理研究实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Reckoning is a Java inference engine, capable of generating text, tokenizing input, computing embeddings, and more.
> L72: Reckoning is capable of running as an API inside your application.

## 星数曲线

```mermaid
xychart-beta
    title "edwardcapriolo/reckoning 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-12-21"]
    y-axis "stars" 44 --> 52
    line [45, 50, 51, 51]
```

2026-11-22 45 → 2026-12-21 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d0d6cf98c501` · [字段定义](../../DATASET.md)*
