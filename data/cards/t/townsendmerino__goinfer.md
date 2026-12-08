# townsendmerino/goinfer

⭐ 32 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/townsendmerino/goinfer) · 个人维护

**Go 开发者的本地 LLM 推理库：无 cgo 单二进制运行**

纯 Go、无 cgo 的本地 LLM 推理实现，以库（go get 导入）、服务器（goinfer-serve，提供 OpenAI/Anthropic API 与 web UI）和单次对话二进制（goinfer-chat）三种形态分发。核心机制包括：以 JSON Schema 约束生成（logit 掩码保证输出可 Unmarshal 为 Go 结构体）、45 个模型家族经 logit-parity 门测试、CPU/CUDA/Metal 后端、从 HuggingFace 拉取 GGUF 或 safetensors，并可将模型烘焙进单个静态二进制。Windows 二进制仅 CPU；JSON Schema 约束仅覆盖其声明的关键字子集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON Schema/Go 结构体约束生成，非法 token 不可达
- 45 个模型家族各有 logit-parity 门测试
- CPU/CUDA/Metal 均无 cgo，WebGPU 为 opt-in cgo 构建
- 单静态二进制分发，模型可烘焙进二进制离线运行

## 适用场景

- 在 Go 程序内嵌推理并要求输出严格匹配结构体
- 将带模型的单文件二进制发给无网/隔离环境的机器
- 本地起一个兼容 OpenAI/Anthropic API 的推理服务给 agent 用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a
> L185: docs/integrations/. A coding agent's first request is about 11,000 tokens. The default GPU context holds it when t

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/goinfer 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-08"]
    y-axis "stars" 25 --> 33
    line [26, 27, 29, 30, 32, 32]
```

2026-11-08 26 → 2026-12-08 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5a9b46bba682` · [字段定义](../../DATASET.md)*
