# gkgy/tarmac

⭐ 3 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/gkgy/tarmac) · [官网](https://github.com/gkgy/tarmac) · 个人维护 · 中文 README

**为 Apple Silicon Mac 提供本地模型统一内存调度与 OpenAI 兼容网关**

在 127.0.0.1:19000 运行的本地多模态 AI 控制面：依据 macOS 内核内存压力与 wired 内存做 micro/warm/exclusive 三级租约调度与空闲回收，暴露 OpenAI 兼容端点（chat/completions、images、audio、videos、ocr 等）及自动路由与工具调用断路器；零侵入扫描 Ollama、LM Studio、Hugging Face/MLX、GGUF、Splash、Strata 六类本机模型来源，提供 18 个 stdio MCP 工具与可导出 SKILL.md。纯 Go arm64 单二进制加原生 Swift 桌面壳，零内嵌 Python；仅支持 Apple Silicon Mac 与 macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于内核内存压力的统一内存租约调度与空闲回收
- OpenAI 兼容多模态端点与 engine: auto_route 自动路由
- 六源零侵入模型扫描，18 个 stdio MCP 工具与 SKILL.md 导出
- 纯 Go 单二进制（CGO_ENABLED=0）+ 原生 Swift 桌面壳

## 适用场景

- 在一台 Mac 上同时调度多个本地推理引擎并共享内存预算
- 给本地模型提供 OpenAI 兼容 API 供现有客户端接入
- 通过 MCP 工具让编码 Agent 管理本机模型与网关

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L37: 在同一台 Apple Silicon Mac（32 GB / 64 GB / 128 GB 统一内存）上同时运行 Ollama、LM Studio、llama.cpp、oMLX、Splash、Strata、ComfyUI、Whis
> L40: - **多模态一等接入**：提供 OpenAI 兼容端点（`/v1/chat/completions`、`/v1/responses`、`/v1/images/generations`、`/v1/audio/transcripti
> L76: - **First-Class Multimodal Gateway**: Serves `/v1/chat/completions` (zero-buffer SSE streaming & tool pass-through)

## 星数曲线

```mermaid
xychart-beta
    title "gkgy/tarmac 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e5a35fad79ef` · [字段定义](../../DATASET.md)*
