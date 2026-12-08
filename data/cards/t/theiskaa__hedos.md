# theiskaa/hedos

⭐ 57 · Rust · MIT · 推送 2026-12-01 · [GitHub](https://github.com/theiskaa/hedos) · [官网](https://hedos.ai) · 个人维护

**无头本地模型引擎：统一发现、安装并以适配运行时服务本机已有模型**

单二进制加本地 HTTP 网关的 Rust 工具：扫描机器上已有的模型存放点（Ollama store、Hugging Face cache、LM Studio、散置 GGUF/safetensors），不移文件统一展示；每个模型按运行时（llama-server、Ollama、OpenAI 兼容端点、Python sidecar）解析，并标注真实上下文长度、聊天模板与工具调用方言。提供终端 TUI（shelf）、下载管理（断点续传、后台 worker）、模型删除、基准测试，以及绑定 loopback 的 OpenAI/Ollama/Anthropic 兼容 HTTP 服务。无图形界面，全部离线运行于本机硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描本机多个模型存放点并统一上架，不移动文件
- 网关同时兼容 OpenAI、Ollama、Anthropic 三种 API 格式，绑定 127.0.0.1
- 内置 llama.cpp 构建（Apple Silicon Metal / Linux CPU），可另装 CUDA/Vulkan 版本
- hedos launch 一键将本地模型接入 Claude Code/Codex/Aider 等编码工具

## 适用场景

- 把散落各处的本地模型统一编排并提供 HTTP 服务
- 为编码 harness 配置无需手动设置的本地模型后端
- 在终端查看模型适配度、内存占用与用量统计
- 批量下载与暂停续传 Hugging Face 模型

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: hedos is a headless engine for the local models already on your machine. It finds them wherever they live, installs
> L116: `hedos serve` binds an OpenAI-, Ollama-, and Anthropic-compatible HTTP server to loopback (`127.0.0.1:43367` by de

## 星数曲线

```mermaid
xychart-beta
    title "theiskaa/hedos 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-08"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-11-08 56 → 2026-12-08 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1f3f26009afc` · [字段定义](../../DATASET.md)*
