# scouzi1966/maclocal-api

⭐ 357 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/scouzi1966/maclocal-api) · 个人维护

**让 Apple Silicon Mac 变成 OpenAI 兼容本地 AI 服务器的 CLI**

AFM 是一个 Swift 编写的 macOS 命令行工具，将 Hugging Face MLX 模型与 Apple 端侧 Foundation Model 暴露为统一的 OpenAI 兼容 API 端点（127.0.0.1:9999/v1），支持聊天、流式、工具调用、结构化输出、logprobs、Vision OCR、语音转录、嵌入及内置 WebUI 与 TUI。仅面向运行 macOS 26+ 的 Apple Silicon 机器；MLX 权重首次使用时从 Hugging Face 下载，DwarfStar 大模型对显存与磁盘要求较高。项目正迁移到 AFMKit 双层架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 OpenAI 兼容端点聚合 MLX、Apple Foundation Models 与 DwarfStar 运行时
- Gateway 模式统一管理 Ollama、LM Studio、Jan 等本地服务器模型列表
- 内置 91 个确定性评测变体的本地模型评测套件
- 原生工具格式自动检测、xgrammar 结构化输出、radix-tree 前缀缓存

## 适用场景

- 在 Mac 上给 Cursor、Cline、Aider 等已有客户端接本地模型
- 为零云依赖的本地 agent 应用提供工具调用与流式推理服务
- 对本地 MLX 模型运行确定性评测并生成 HTML 报告
- 通过 Gateway 聚合多个本地推理服务器

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L39: AFM turns an Apple Silicon Mac into a private, OpenAI-compatible AI server. Run Hugging Face MLX models or Apple’s 
> L7: OpenAI compatible
> L176: |Runtime|Best for|Start it|

## 星数曲线

```mermaid
xychart-beta
    title "scouzi1966/maclocal-api 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 352 --> 358
    line [354, 353, 354, 355, 354, 355, 356, 357, 357]
```

2026-11-24 354 → 2026-12-23 357（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `861b624b473c` · [字段定义](../../DATASET.md)*
