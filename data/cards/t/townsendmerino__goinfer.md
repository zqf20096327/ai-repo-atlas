# townsendmerino/goinfer

⭐ 32 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/townsendmerino/goinfer) · [官网](https://goinfer.dev) · 个人维护

**纯 Go 的本地 LLM 推理库：无 cgo、单静态二进制、结构化输出**

在 Go 程序内运行开放权重 LLM 的推理库：纯 Go 实现、无 cgo、不依赖 Python/llama.cpp/C 工具链。核心机制是基于字节级文法的 logit 掩码，把生成约束到 Go struct 或 JSON Schema，非法 token 不可达；支持 72 个模型家族并经 logit-parity 门校验，后端覆盖 CPU、CUDA、Metal，WebGPU 为可选 cgo 构建。同时提供 goinfer-serve（OpenAI/Anthropic API、web UI）与 goinfer-chat 二进制，可从 HuggingFace 拉取 GGUF。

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

## 能力要点

- 生成约束到 Go struct/JSON Schema，非法 token 不可达
- 支持 72 个模型家族，经 logit-parity 门对照参考前向校验
- CPU/CUDA/Metal 后端无 cgo，WebGPU 为可选 cgo 构建
- 单静态二进制，可选将模型烘焙进二进制，离线运行

## 适用场景

- 在 Go 服务中直接嵌入 LLM 推理并获得结构化输出
- 发票等文档图像读取后映射到定义好的 Go struct
- 本地启动兼容 OpenAI/Anthropic API 的推理服务器

## 场景标签

`推理引擎` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a
> L102: `m.NewSession` run turns (reusing prompt KV across a session); `infer.GenerateStruct[T]` returns a

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/goinfer 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-25"]
    y-axis "stars" 26 --> 33
    line [27, 29, 30, 32, 32]
```

2026-11-26 27 → 2026-12-25 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1b7caa918f5b` · [字段定义](../../DATASET.md)*
