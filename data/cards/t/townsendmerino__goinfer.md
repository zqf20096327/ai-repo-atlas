# townsendmerino/goinfer

⭐ 32 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/townsendmerino/goinfer) · 个人维护

**给 Go 开发者的纯 Go 本地 LLM 推理库与服务器**

纯 Go、无 cgo 的本地 LLM 推理实现：可作为库嵌入 Go 程序（go get 导入），也提供三个二进制形态——goinfer-serve 服务器（OpenAI 与 Anthropic API、Web UI）、单次对话的 goinfer-chat、以及模型烘焙进单文件的 runtime。支持从 safetensors 或 GGUF 读取权重，从 HuggingFace 拉取模型，支持 CPU/CUDA/Metal 后端（WebGPU 为可选 cgo 构建）。关键机制包括 JSON Schema 约束生成、工具调用约束与置信度报告；71 个模型家族各经 logit-parity 门与参考实现比对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Go 无 cgo，单静态二进制，可交叉编译，可离线运行且无遥测
- JSON Schema 约束生成：非法 token 在生成阶段即被屏蔽，输出保证可 json.Unmarshal
- 71 个模型家族，各经 logit-parity 门与参考前向比对
- 服务器提供 OpenAI 与 Anthropic 兼容 API、Web UI，支持视觉与嵌入端点

## 适用场景

- 在 Go 程序里嵌入本地 LLM 推理并强制输出符合 Go struct 的 JSON
- 在没有 Python 与 C 工具链的环境用单个二进制跑本地模型
- 本地起 OpenAI 兼容端点供 Claude Code 等 agent 调用
- 扫描发票等文档经 GLM-OCR 读取后按 schema 输出结构化字段

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a
> L101: Requires Go 1.27+. A walkthrough of this example, the struct and schema constraints, and

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/goinfer 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-19"]
    y-axis "stars" 25 --> 33
    line [26, 27, 29, 30, 32, 32]
```

2026-11-20 26 → 2026-12-19 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4ed3138c3696` · [字段定义](../../DATASET.md)*
