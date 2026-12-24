# townsendmerino/goinfer

⭐ 32 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/townsendmerino/goinfer) · [官网](https://goinfer.dev) · 个人维护

**纯 Go 实现的本地 LLM 推理库与服务，免 cgo 免 Python**

以 Go 库形式在程序内运行开源权重 LLM：纯 Go 实现、无 cgo，可交叉编译为单一静态二进制，并可将模型打包进二进制。核心机制是对生成过程做基于 Go struct/JSON Schema 的语法约束（logit 掩码），非法 token 在生成层面不可达；支持 72 个模型家族，经与参考前向的 logit-parity 门控验证。同时提供 goinfer-serve 服务器（OpenAI/Anthropic API + Web UI）与 goinfer-chat 单次对话二进制，可从 HuggingFace 拉取 GGUF，支持 CPU、CUDA、Metal 后端，WebGPU 为可选 cgo 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Go、无 cgo、无 Python/llama.cpp/C 工具链依赖的推理实现
- JSON Schema/Go struct 约束生成，非法 token 不可达，并报告逐字段置信度
- 72 个模型家族，logit-parity 门控对照参考前向验证
- 提供服务器（OpenAI/Anthropic API、Web UI）与含模型的单文件二进制

## 适用场景

- 在 Go 程序内嵌 LLM 推理并保证输出符合 Go struct
- 离线环境下本地运行 LLM，无需外部服务
- 用约束生成从扫描发票图片提取结构化字段
- 通过 OpenAI/Anthropic 兼容 API 在本地提供推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L13: - **CPU, CUDA and Metal**, cgo-free; **WebGPU** as an opt-in cgo build.
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/goinfer 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-24"]
    y-axis "stars" 26 --> 33
    line [27, 29, 30, 32, 32]
```

2026-11-25 27 → 2026-12-24 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2a7e1c062875` · [字段定义](../../DATASET.md)*
