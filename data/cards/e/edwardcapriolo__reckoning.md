# edwardcapriolo/reckoning

⭐ 51 · Java · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/edwardcapriolo/reckoning) · 个人维护

**Java 版 LLM 推理引擎：生成/嵌入/分类本地运行**

基于 Java 的大语言模型推理引擎，提供文本生成、分词、embedding 计算与文本分类能力，支持 gemma2、llama、mistral、qwen2/qwen3、mixtral、granite 等模型架构。可作为嵌入式库在应用内运行，也可通过 HTTP 服务提供 chat/completions 与 embedding 接口。性能依赖 safetensors 加载、Project Panama 向量运算、JNI 原生 SIMD/GPU 内核与 JQ4 Q4 量化权重；KV 缓存支持内存与磁盘映射两种模式。通过 Docker 镜像或源码构建（需 JDK）运行。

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

- 支持生成、embedding、文本分类三类推理
- 提供 /chat/completions 风格 HTTP 推理服务
- Panama SIMD、JNI 原生内核与 WebGPU/Dawn 输出投影加速
- 支持 LoRA/PEFT 适配器、guided generation 与工具调用解析

## 适用场景

- 在 Java 应用中嵌入小量化模型做本地推理
- 搭建本地 HTTP 推理服务供编码助手或插件调用
- 用 embedding 模型做语义搜索与 RAG
- 在 CPU 环境做扩散式生成等推理研究

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Reckoning is a Java inference engine, capable of generating text, tokenizing input, computing embeddings, and more.
> L124: #### HTTP enabled inference engine (inference as a service)

## 星数曲线

```mermaid
xychart-beta
    title "edwardcapriolo/reckoning 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-23", "2026-11-27", "2026-12-09"]
    y-axis "stars" 43 --> 52
    line [44, 45, 50, 51, 51]
```

2026-11-10 44 → 2026-12-09 51（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1142c62a810c` · [字段定义](../../DATASET.md)*
