# ggml-org/llama.cpp

⭐ 139,248 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ggml-org/llama.cpp) · [官网](https://llama.app) · 组织维护

**C/C++ 实现的本地与云端 LLM 推理运行时**

基于 ggml 库构建的 LLM（含多模态 MLLM）推理项目，目标是在广泛的硬件上以最小配置实现本地与云端推理。提供 cli、completion、server 等工具，llama-server 暴露 OpenAI 兼容 REST API；可直接从 Hugging Face 下载 GGUF 模型运行，支持 TTS 模型与 GBNF 语法。安装途径包括 curl/powershell 安装脚本、官网指引、Docker、预编译二进制与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,445 位贡献者
- 涨星:近 1 天 **+145**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 508,430(100 个 release)
- 平台:WEB · 协议:OPENAI-API

## 能力要点

- C/C++ 实现的 LLM 与多模态模型推理，构建于 ggml 库之上
- llama-server 提供 OpenAI 兼容 REST API
- llama cli 可直接从 Hugging Face 下载并运行 GGUF 模型
- 支持 TTS 模型与 GBNF 语法约束

## 适用场景

- 在本地硬件上下载并运行 GGUF 模型推理
- 启动 OpenAI 兼容 API 服务器供应用接入
- 在 Docker 或多 GPU 环境中部署推理服务
- 运行 VLM/TTS 等多模态模型的本地会话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  LLM inference in C/C++
> L18: The main goal of `llama.cpp` is to enable LLM (and MLLM) inference with minimal setup and state-of-the-art performa
> L46: llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF

## 星数曲线

```mermaid
xychart-beta
    title "ggml-org/llama.cpp 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 134974 --> 139636
    line [135362, 135663, 135642, 135749, 135860, 135971, 136113, 136087, 136275, 136390, 136509, 136495, 136632, 136831, 137009, 137134, 137294, 137596, 137927, 138087, 138471, 138705, 138860, 139028, 139170, 139248]
```

2026-11-17 135,362 → 2026-12-16 139,248（+3,886）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7e4c73904d99` · [字段定义](../../DATASET.md)*
