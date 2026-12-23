# zouyee/dmlx

⭐ 63 · Zig · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/zouyee/dmlx) · 个人维护

**Apple Silicon 上的本地 LLM 推理运行时，供 agent 接入**

dmlx 是用 Zig 编写的 Apple Silicon 本地推理运行时，底层基于 Apple MLX 与自定义 Metal 内核，另含 SSD 流式加载 MoE 专家的独立原生路径。以 OpenAI/Anthropic 兼容 API 提供服务，面向把模型接到 agent harness（Claude Code、Codex、aider、Cline）的用户，提供模型感知投机解码、KV 前缀复用、模型一键拉取与 CLI 管理。项目自述为实验性，旗舰配置经过基准测试，其他架构为兼容路径；仅支持 macOS Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI Chat Completions 与 Anthropic Messages 双 API（含工具与流式）
- 模型特定投机解码与 SSD 冷专家流式加载，可在 48GB 内存运行 284B MoE
- dmlx connect/pull/setup 一键接入检测到的编码 agent 并拉取模型
- 服务进程不依赖 Python 运行时，tarball 自带 MLX 库

## 适用场景

- 在 Mac 本地为 Claude Code/Codex 等 agent 提供推理后端
- 内存受限下运行超出统一内存的大 MoE 模型
- 本地全双工语音+视觉实时服务场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Agent-grade local inference on Apple Silicon.**
> L5: A Zig inference runtime for Apple Silicon, built for model-specific speculative decoding and memory-bounded local ex
> L13: `dmlx` runs local language models through a Zig-controlled serving and inference stack backed by Apple MLX, custom 

## 星数曲线

```mermaid
xychart-beta
    title "zouyee/dmlx 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-23"]
    y-axis "stars" 60 --> 64
    line [61, 62, 61, 62, 63, 63]
```

2026-11-24 61 → 2026-12-23 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ded1ddc022df` · [字段定义](../../DATASET.md)*
