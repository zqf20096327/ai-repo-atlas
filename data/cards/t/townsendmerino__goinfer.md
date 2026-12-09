# townsendmerino/goinfer

⭐ 32 · Go · MIT · 推送 2026-12-08 · [GitHub](https://github.com/townsendmerino/goinfer) · 个人维护

**Go 开发者的纯 Go 本地 LLM 推理库，无 cgo 单静态二进制**

纯 Go 实现的本地 LLM 推理库，支持 GGUF 与 safetensors，编译为单静态二进制，无 Python、无 C 工具链、无守护进程。以三种形态提供：Go 库（decoder/tokenizer 包）、OpenAI 与 Anthropic 兼容 API 的服务器 goinfer-serve（带 web UI）、单次聊天二进制 goinfer-chat。提供 JSON Schema 约束生成保证输出类型、工具调用约束、逐字段置信度报告，支持 53 个模型家族并经 logit-parity 门测试，模型可从 HuggingFace 拉取或直接嵌入二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Go 无 cgo，交叉编译为单静态二进制，可离线运行
- JSON Schema/Go struct 约束生成，无效 token 不可达
- 服务器提供 OpenAI 与 Anthropic 兼容 API 及本地 web UI
- 53 个模型家族经 logit-parity 门验证

## 适用场景

- 在 Go 程序中嵌入本地 LLM 推理
- 为编码 agent 提供本地 OpenAI/Anthropic 兼容 API 端点
- 把模型打包成单文件在气隙机器上运行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a
> L98: Requires Go 1.27+. A walkthrough of this example, the struct and schema constraints, and

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/goinfer 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-07", "2026-12-09"]
    y-axis "stars" 25 --> 33
    line [26, 27, 29, 30, 32, 32]
```

2026-11-10 26 → 2026-12-09 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4fe8cff879f7` · [字段定义](../../DATASET.md)*
