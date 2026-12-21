# townsendmerino/goinfer

⭐ 32 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/townsendmerino/goinfer) · 个人维护

**Go 开发者的纯 Go 无 cgo 本地 LLM 推理库与服务器**

以 Go 库、服务器二进制（goinfer-serve）和单次聊天二进制（goinfer-chat）三种形态分发，从 safetensors 或 GGUF 运行 71 个模型家族，无需 Python、llama.cpp、C 工具链或守护进程。关键机制：基于字节级文法的 logit 掩码约束生成，使输出保证符合 Go struct/JSON Schema，工具调用同样受约束；支持从 HuggingFace 直接拉取模型（含 gated 仓库 token）。发布 24 个 macOS/Linux/Windows（amd64/arm64）静态二进制，Windows 构建仅 CPU；服务器暴露 OpenAI 与 Anthropic 兼容 API 并内置本地 web UI。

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

- 纯 Go 无 cgo，单静态二进制，可将模型烘焙进二进制
- JSON Schema/Go struct 级生成约束，非法 token 不可达
- 提供 OpenAI 与 Anthropic 兼容 API 的内置服务器与 web UI
- CPU/CUDA/Metal 后端，WebGPU 为 opt-in cgo 构建

## 适用场景

- 在 Go 程序内嵌 LLM 推理并保证输出符合结构化类型
- 离线/边缘环境运行本地模型，无遥测无联网
- 用兼容 OpenAI API 的本地服务器给 Claude Code 等代理提供后端
- 扫描发票图片经 GLM-OCR 直接得到 Go struct

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a
> L85: go get github.com/townsendmerino/goinfer/decoder@latest github.com/townsendmerino/goinfer/tokenizer@latest

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/goinfer 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-21"]
    y-axis "stars" 25 --> 33
    line [26, 27, 29, 30, 32, 32]
```

2026-11-22 26 → 2026-12-21 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8a76eb2429ba` · [字段定义](../../DATASET.md)*
