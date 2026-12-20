# townsendmerino/goinfer

⭐ 32 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/townsendmerino/goinfer) · 个人维护

**给 Go 开发者的纯 Go 本地 LLM 推理库与服务器**

以纯 Go、无 cgo 实现的本地 LLM 推理组件：可作为 Go 库（go get 引入 decoder/tokenizer 包）在程序内运行开源权重模型，也提供 goinfer-serve（OpenAI 与 Anthropic API、Web UI）和 goinfer-chat 两个二进制。支持从 safetensors 或 GGUF 加载，71 个模型家族，约束生成到 Go 结构体或 JSON Schema（不可产出违反 schema 的 token），支持 CPU/CUDA/Metal 后端，可完全离线运行，仅拉取模型时访问 HuggingFace。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Go 无 cgo 实现，单静态二进制，可交叉编译
- 结构体/JSON Schema 约束生成，非法 token 不可达
- 71 个模型家族经 logit-parity 门控验证
- CPU/CUDA/Metal 后端，WebGPU 为可选 cgo 构建

## 适用场景

- 在 Go 程序内嵌 LLM 推理并强制输出结构化 JSON
- 本地起一个兼容 OpenAI/Anthropic API 的推理服务器
- 完全离线环境下运行本地大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a
> L213: The HTTP surface (OpenAI, Anthropic, multi-model, vision, embeddings, admin) is in

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/goinfer 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-20"]
    y-axis "stars" 25 --> 33
    line [26, 27, 29, 30, 32, 32]
```

2026-11-21 26 → 2026-12-20 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b3cbf6e0c5e5` · [字段定义](../../DATASET.md)*
