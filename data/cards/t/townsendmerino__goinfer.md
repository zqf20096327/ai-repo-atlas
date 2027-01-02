# townsendmerino/goinfer

⭐ 37 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/townsendmerino/goinfer) · [官网](https://goinfer.dev) · 个人维护

**给 Go 开发者的纯 Go LLM 推理库：无 cgo、单静态二进制**

在 Go 程序内运行开放权重 LLM 的库与二进制：核心机制是结构化生成约束——从 Go struct 或 JSON Schema 编译成字节级语法掩码，违反 schema 的 token 在生成中被屏蔽，输出可直接 json.Unmarshal；工具调用同样受语法约束。支持 GGUF/safetensors 与 hf: 引用拉取模型，72 个模型家族经 logit-parity 门测试。另提供 goinfer-serve（OpenAI/Anthropic API + Web UI）与 goinfer-chat 两个二进制，支持 CPU/CUDA/Metal 后端，WebGPU 为可选 cgo 构建。需 Go 1.27+（库用法）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- struct/JSON Schema 约束生成，非法 token 不可达而非重试
- 纯 Go 无 cgo，可交叉编译，模型可打包进单个静态二进制
- CPU、CUDA、Metal 后端，WebGPU 为可选 cgo 构建
- goinfer-serve 提供 OpenAI/Anthropic 兼容 API 与内嵌 Web UI

## 适用场景

- 在 Go 服务中直接调用本地模型并保证输出符合 Go struct
- 拉起本地 OpenAI/Anthropic 兼容推理端点
- 构建一个文件内含模型与运行时的离线分发程序
- 从扫描发票等图像抽取结构化字段（GLM-OCR）

## 场景标签

`OCR` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a
> L104: (`server.NewHandler` + `server.Transport`) exposes the full OpenAI/Anthropic HTTP surface in-process with

## 星数曲线

```mermaid
xychart-beta
    title "townsendmerino/goinfer 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 29 --> 38
    line [30, 32, 35, 36, 37, 37]
```

2026-12-04 30 → 2027-01-02 37（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `28f7b6ffc796` · [字段定义](../../DATASET.md)*
