# ggml-org/llama.cpp

⭐ 138,860 · C++ · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ggml-org/llama.cpp) · [官网](https://llama.app) · 组织维护

**给开发者的本地 LLM C/C++ 推理引擎**

基于 ggml 库构建的 LLM（含多模态 MLLM）推理项目，提供 CLI 工具、OpenAI 兼容的 REST API 服务器、TTS 模型支持与 GBNF 语法约束，可在本地与云端多种硬件上运行。安装方式包括 curl/powershell 脚本、Docker、预编译二进制与源码构建，模型可直接从 Hugging Face 拉取运行。附带 Android 构建、多 GPU、性能调优等开发文档。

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

- 最小配置实现 LLM/MLLM 推理，基于 ggml 库
- 提供 OpenAI 兼容的 llama-server REST API
- 支持 Docker 运行与预编译二进制分发
- 支持 GBNF 语法、TTS 模型与多模态

## 适用场景

- 在本地硬件上运行 GGUF 格式模型做推理
- 部署 OpenAI 兼容 API 服务器提供模型服务
- 在 Android 或多 GPU 环境构建运行推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  LLM inference in C/C++
> L18: The main goal of `llama.cpp` is to enable LLM (and MLLM) inference with minimal setup and state-of-the-art performa
> L45: # Launch OpenAI-compatible API server

## 星数曲线

```mermaid
xychart-beta
    title "ggml-org/llama.cpp 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 134480 --> 139089
    line [134864, 135045, 135183, 135362, 135663, 135642, 135749, 135860, 135971, 136113, 136087, 136275, 136390, 136509, 136495, 136632, 136831, 137009, 137134, 137294, 137596, 137927, 138087, 138471, 138705]
```

2026-11-13 134,864 → 2026-12-12 138,705（+3,841）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `43a106b2fa6d` · [字段定义](../../DATASET.md)*
