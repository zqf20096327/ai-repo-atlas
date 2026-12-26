# Heman10x-NGU/blood.cpp

⭐ 37 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Heman10x-NGU/blood.cpp) · 个人维护

**Blood 语言+Metal 编写的本地 LLM 推理引擎，多 agent 共享前缀**

用 Blood 0.0.22 与 Apple Metal 从零实现的 llama.cpp 替代实现，面向 Apple Silicon（已在 M4/16GB 验证），读取 HuggingFace GGUF 权重，零拷贝 mmap 进统一 GPU 内存。核心机制是共享前缀 KV cache 每步只读一次的自定义 Metal kernel，支持最多 16 个并发本地 agent 共享同一长 prompt。编译期由 Blood 编译器强制无网络能力，单一 491 KB 二进制，MIT 许可。目前仅支持 macOS 15+ 与 Llama-3.2 系列的贪心解码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 共享前缀 KV cache 每步单次读取的 Metal kernel，支持 8/16 并发 agent
- 编译期无网络能力保证（caps 声明不含 .Net），零 unsafe Blood 核心
- 直接加载未修改的 HuggingFace GGUF（Q4_0/Q4_1/Q6_K/F32）
- 491 KB 单二进制，Metal shader 内嵌

## 适用场景

- 在 Apple Silicon Mac 上本地运行多个共享同一系统提示词的并发 agent
- 对比 llama.cpp 的并发前缀解码性能基准测试
- 研究 Metal kernel 实现的 KV cache 共享机制

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: **`llama.blood`** is a ground-up native LLM inference engine in Blood `0.0.22` and Apple Metal for Apple Silicon (t
> L28: - **Compile-time no-network guarantee:** `src/package.blood` declares `caps: [.Env, .Fs, .Process, .Stdio, .Tty]` —


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5700fcafb74f` · [字段定义](../../DATASET.md)*
