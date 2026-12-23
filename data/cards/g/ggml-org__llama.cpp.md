# ggml-org/llama.cpp

⭐ 140,259 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ggml-org/llama.cpp) · [官网](https://llama.app) · 组织维护

**在本地与云端多硬件上以 C/C++ 运行 LLM 推理的工具**

基于 ggml 库构建的 LLM 与多模态模型推理引擎，目标是以最小配置在广泛的硬件上实现本地与云端推理。提供 cli、server、completion、TTS、GBNF 语法等工具，llama-server 暴露 OpenAI 兼容的 REST API。安装途径包括 curl/PowerShell 脚本、官网安装器、Docker、预编译二进制与源码构建；模型可直接从 Hugging Face 拉取 GGUF 运行。README 未给出具体硬件配置要求。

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

- 提供 OpenAI 兼容的 REST API 服务器（llama-server）
- 支持从 Hugging Face 直接下载并运行 GGUF 模型
- 覆盖本地与云端、广泛硬件的推理支持，含 Multi-GPU 与 Android 构建文档
- 工具链包括 CLI、completion、server、TTS 与 GBNF 语法

## 适用场景

- 在本地机器上无 GPU 集群地运行大语言模型推理
- 通过 llama-server 向应用提供 OpenAI 兼容的推理接口
- 在 Android 或多 GPU 环境下部署推理

## 场景标签

`推理引擎` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L18: The main goal of `llama.cpp` is to enable LLM (and MLLM) inference with minimal setup and state-of-the-art performa
> L20: The `llama.cpp` project is built on top of the ggml library.
> L46: llama serve -hf ggml-org/Qwen3.5-0.8B-GGUF

## 星数曲线

```mermaid
xychart-beta
    title "ggml-org/llama.cpp 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 135670 --> 140676
    line [136113, 136087, 136275, 136390, 136509, 136495, 136632, 136831, 137009, 137134, 137294, 137596, 137927, 138087, 138471, 138705, 138860, 139028, 139170, 139248, 139353, 139574, 139738, 139864, 139986, 140121, 140259]
```

2026-11-24 136,113 → 2026-12-23 140,259（+4,146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e1454951c11f` · [字段定义](../../DATASET.md)*
