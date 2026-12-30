# yoel3imari/modelsift

⭐ 12 · TypeScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/yoel3imari/modelsift) · 个人维护

**按本机硬件预算匹配可运行开源 LLM 的桌面应用与网关**

ModelSift 是本地模型选型与运行桌面工具（Tauri 2 + Rust + React 19）：读取 Apple Silicon 统一内存、NVIDIA/AMD GPU 或 CPU RAM，按权重+KV cache+开销做内存测算，给出 Fits/Tight Fit/Exceeds Limits 判定，再从 HuggingFace 拉取校验过的 GGUF 文件并管理 llama-server sidecar 运行。内置 140 个预验证模型目录、双模型并排对比与基准评分。提供 OpenAI 兼容本地网关（127.0.0.1:13370/v1）供开发工具接入，另附 modelsift CLI。预装包要求 Linux glibc 2.39+/macOS 15+，旧系统需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 GQA KV cache 量化与上下文窗口的实时硬件适配测算
- 140 个预验证模型目录，含 OCR/VLM、嵌入与对话模型
- OpenAI 兼容本地网关，供 Cursor/Cline/Aider/SDK 接入
- 零下载头探测：仅读 GGUF 头即得层数/量化信息

## 适用场景

- 下载前判断某个开源 LLM 是否能在本机 VRAM/RAM 内运行
- 给本地编码助手（Cursor/Cline/Aider）提供 OpenAI 兼容端点
- 对已装模型做一键基准测试并保存 JSON 报告
- 无头服务器上用 CLI 管理本地模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L32: ModelSift exists to take that guesswork out. It's a small, fast desktop app built with **Tauri 2**, **Rust**, and *
> L45: * **Works with the tools you already use:** A zero-buffering OpenAI gateway fixed at `http://127.0.0.1:13370/v1`. P
> L47: * **It manages the server for you:** Spawns and watches the `llama-server` sidecar, waits for it to become healthy,

## 星数曲线

```mermaid
xychart-beta
    title "yoel3imari/modelsift 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-01 12 → 2026-12-30 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `934a3e056887` · [字段定义](../../DATASET.md)*
