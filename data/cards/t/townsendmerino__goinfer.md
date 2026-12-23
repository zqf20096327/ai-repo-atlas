# townsendmerino/goinfer

⭐ 32 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/townsendmerino/goinfer) · [官网](https://goinfer.dev) · 个人维护

**纯 Go 的本地 LLM 推理库与服务器，无 cgo 单静态二进制**

以库与二进制两种形式运行开源权重 LLM：库经 `go get` 引入，支持将生成约束到 Go struct 或 JSON Schema（logit 掩码语法保证输出可解析），并提供嵌入/重打分；同时发布 goinfer-serve 服务器（OpenAI/Anthropic 兼容 API、web UI）与 goinfer-chat 单发运行时，可从 HuggingFace 拉取 GGUF 或将模型烘焙进单个静态二进制。后端覆盖 CPU、CUDA、Metal，Windows 构建仅 CPU。支持 72 个模型家族，经 logit-parity 门验证。需 Go 1.27+。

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

- JSON Schema/Go struct 约束生成，非法 token 不可达
- 无 cgo、无 Python、无 daemon，单静态二进制可内嵌模型
- CPU/CUDA/Metal 后端，WebGPU 为可选 cgo 构建
- 提供 OpenAI 与 Anthropic 兼容 API 的服务器与 web UI

## 适用场景

- 在 Go 程序中内嵌 LLM 并保证输出符合结构体定义
- 发票等文档读取后直接得到结构化 Go struct
- 本地启动兼容 OpenAI API 的推理端点供 agent 使用
- 离线环境运行带模型的单一可执行文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a
> L107: Requires Go 1.27+. A walkthrough of both levels, struct and schema constraints, and

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/goinfer 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-23"]
    y-axis "stars" 25 --> 33
    line [26, 27, 29, 30, 32, 32]
```

2026-11-24 26 → 2026-12-23 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7b621f045cbd` · [字段定义](../../DATASET.md)*
