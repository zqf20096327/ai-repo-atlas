# townsendmerino/goinfer

⭐ 32 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/townsendmerino/goinfer) · [官网](https://goinfer.dev) · 个人维护

**给 Go 开发者的纯 Go 本地 LLM 推理库与服务器**

纯 Go、无 cgo 的本地 LLM 推理实现：以库、服务器与单次聊天二进制三种形态提供，可从 safetensors 或 GGUF 运行 71 个模型家族，支持 CPU/CUDA/Metal 后端与 WebGPU 可选构建。核心机制包括 JSON Schema 约束生成（logit 掩码保证输出可被 json.Unmarshal）、工具调用约束、字段置信度报告与 GLM-OCR 文档识别示例；模型可经 HuggingFace 拉取或烘焙进二进制，离线运行。服务器暴露 OpenAI 与 Anthropic 兼容 API 并内置 Web UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON Schema/Go struct 约束生成，非法 token 不可达
- 71 个模型家族经 logit-parity 门验证
- 单静态二进制，模型可烘焙进文件，离线运行无遥测
- 服务器提供 OpenAI + Anthropic API 与本地 Web UI

## 适用场景

- 在 Go 程序内嵌 LLM 并强制输出结构化 JSON
- 本地运行开源模型并提供 OpenAI 兼容端点
- 从扫描发票图像识别并输出结构化字段
- 为 Claude Code、opencode 等 agent 提供本地推理后端

## 场景标签

`推理引擎` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L6: **Run an open-weight LLM inside your Go program.** Pure Go, no cgo: `go get` it, import it,
> L12: - **71 model families**, each validated on released weights and behind a logit-parity gate against a reference forw
> L18: Also ships as a ready-made server (`goinfer-serve`: OpenAI and Anthropic APIs, web UI) and a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d001dffa4735` · [字段定义](../../DATASET.md)*
