# edwardcapriolo/reckoning

⭐ 51 · Java · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/edwardcapriolo/reckoning) · 个人维护

**Java 实现的 LLM 推理引擎：本地生成文本、嵌入与分类**

纯 Java 的 LLM 推理引擎，支持多种模型架构的文本生成、token 化、嵌入计算与文本分类；可作为库嵌入应用，也可启动 HTTP 服务暴露 /chat/completions、/v1/completions 等接口，兼容常见推理服务 API 风格（部分功能未实现）。运行时自动从 HuggingFace 下载模型并存储。性能路径包括 safetensors 加载、内存映射存储、Project Panama 向量运算、JNI 原生 SIMD/GPU 内核与 JQ4 Q4 量化权重；支持 LoRA 适配器、引导解码、KV 缓存、张量并行与 Docker 部署。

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

- 支持 gemma2、llama、qwen2/3、mixtral 等多种模型架构的生成、嵌入与分类
- HTTP 推理服务兼容 /chat/completions 风格 API，含流式输出、工具调用与引导解码
- 张量引擎可选 Panama 向量、JNI 原生 SIMD、WebGPU/Dawn GPU 或 Naive 实现
- 支持 LoRA/PEFT 适配器、张量并行与 KV 缓存（前缀缓存、磁盘存储）

## 适用场景

- 在 Java 应用中嵌入运行本地量化 LLM 实现文本生成
- 用 Docker 起本地推理服务，接入编码助手或 Maven 代码生成插件
- 基于嵌入模型做语义搜索、检索与 RAG
- 在 CPU 上研究扩散式生成与推理内核性能

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Reckoning is a Java inference engine, capable of generating text, tokenizing input, computing embeddings, and more.
> L38: - Industry-standard chat API Explains `/chat/completions`, generated API models, request mapping, streaming, tools,
> L71: Reckoning is capable of running as an API inside your application.

## 星数曲线

```mermaid
xychart-beta
    title "edwardcapriolo/reckoning 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-27", "2026-12-20"]
    y-axis "stars" 44 --> 52
    line [45, 50, 51, 51]
```

2026-11-21 45 → 2026-12-20 51（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `66b33fe25404` · [字段定义](../../DATASET.md)*
