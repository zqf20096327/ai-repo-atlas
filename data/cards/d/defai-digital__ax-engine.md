# defai-digital/ax-engine

⭐ 40 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/defai-digital/ax-engine) · [官网](https://ax-engine.app) · 组织维护

**在 Apple Silicon 上本地运行语言/视觉/语音模型的引擎，含桌面应用与 OpenAI 兼容服务器**

基于 MLX 的本地推理引擎，提供三种使用入口：macOS 桌面应用（模型目录下载、Playground 对话、内置服务器）、CLI 服务器（OpenAI 兼容 API，支持 /v1/chat/completions 与 /v1/models）以及 Python/Rust SDK 内嵌推理。支持文本、嵌入、视觉、语音等多模态端点，按会话维护调度器并流式输出 SSE 增量。桌面版要求 Apple Silicon 与 macOS 26.2+，官方 GPU 支持聚焦 M5 及以上，M1–M4 可继续使用但性能与兼容性可能不同。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 服务器（/v1/chat/completions、/v1/models），支持 SSE 流式输出
- macOS 桌面应用与 CLI 服务器与 Python/Rust SDK 三种接入方式
- 支持语言、嵌入、视觉、语音、视频、OCR 等按 checkpoint 定义的输入与端点
- 附带 AX Quant 量化工具链与 AXQ MXFP4 模型包格式

## 适用场景

- 在 Mac 上离线运行大语言模型进行对话
- 为本地客户端或 agent 提供 OpenAI 兼容推理端点
- 在 Python 或 Rust 项目中嵌入本地模型推理
- 在 Apple Silicon 上对量化模型做性能测量与对比

## 场景标签

`推理引擎` `多模态` `OCR` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L9: Run language, embedding, and supported vision and speech models locally
> L15: |Serve models from Terminal or connect an OpenAI-compatible client|Run the CLI server|
> L190: HTTP and in-process callers enter the session layer. For a native generation step, AX admits runnable work, plans 

## 星数曲线

```mermaid
xychart-beta
    title "defai-digital/ax-engine 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 34 --> 41
    line [35, 36, 37, 38, 39, 40, 40]
```

2026-12-04 35 → 2027-01-02 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e7bc4826d601` · [字段定义](../../DATASET.md)*
