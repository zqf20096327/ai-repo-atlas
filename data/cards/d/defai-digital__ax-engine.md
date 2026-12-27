# defai-digital/ax-engine

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/defai-digital/ax-engine) · [官网](https://ax-engine.app) · 组织维护

**在 Apple Silicon 上本地运行语言/嵌入/视觉/语音模型的推理引擎**

基于 MLX 的本地推理引擎，提供三种使用形态：macOS 桌面应用（含模型目录下载、Playground、系统设置）、CLI 服务器（OpenAI 兼容 HTTP 端点，支持 SSE 流式）以及 Python/Rust SDK 内嵌推理。架构上含会话层与调度器，按模型维护独立 session，执行 decode-first 批处理。限制方面：桌面应用要求 Apple Silicon 与 macOS 26.2+，M1 不支持；CLI 示例的 27B 模型包需约 20 GB 磁盘与 32 GB 统一内存；README 附带与其他引擎（oMLX、mlx-lm 等）在 M5 Max 上的性能对照表。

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

- macOS 应用、CLI 服务器、Python/Rust SDK 三种启动方式
- OpenAI 兼容服务器（/v1/chat/completions、/v1/models），SSE 流式输出
- 支持语言、嵌入及部分视觉、语音模型的本地推理
- 提供 DFlash2 投机解码路径与模型包认证/资格记录

## 适用场景

- 在没有外网 API 的 Mac 上运行本地聊天与嵌入服务
- 通过 OpenAI 兼容端点把本地模型接入现有客户端或 agent
- 在 Apple Silicon 上用 Python 或 Rust 做进程内推理
- 按统一内存大小从模型目录选择合适的本地模型

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9: Run language, embedding, and supported vision and speech models locally
> L15: |Serve models from Terminal or connect an OpenAI-compatible client|Run the CLI server|
> L181: HTTP and in-process callers enter the session layer. For a native generation step, AX admits runnable work, plans 

## 星数曲线

```mermaid
xychart-beta
    title "defai-digital/ax-engine 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 33 --> 40
    line [34, 35, 36, 37, 38, 39, 39]
```

2026-11-28 34 → 2026-12-27 39（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d026f62cc10f` · [字段定义](../../DATASET.md)*
