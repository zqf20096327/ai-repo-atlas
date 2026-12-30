# ShelbyJenkins/llm_client

⭐ 254 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ShelbyJenkins/llm_client) · 个人维护

**Rust 开发者管理并调用本地 llama.cpp 服务的类型化接口库**

提供 lmcpp crate：自动下载、构建并缓存 llama.cpp 工具链，以 Unix-domain-socket 方式连接 llama-server，为全部 server 参数与各 HTTP 端点（completion/infill/embeddings/tokenize/lora-adapters/metrics 等）提供类型化的请求/响应封装，支持流式输出与 OpenAI 兼容端点透传。附带两个 CLI 工具管理工具链与服务器生命周期。支持 Linux/macOS/Windows，覆盖 CPU、CUDA、Metal 后端。项目已缩小范围，专注 llama.cpp 集成，不再维护原 llm_client 的多模型接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动化下载/构建/缓存 llama.cpp 工具链，多版本并存
- 全部 llama-server 端点的类型化请求/响应封装与流式输出
- UDS IPC 连接方式，支持 CPU/CUDA/Metal
- 附 lmcpp-toolchain-cli 与 lmcpp-server-cli 两个命令行工具

## 适用场景

- 在 Rust 应用中集成本地 llama-server 推理服务
- 管理多个版本的 llama.cpp 工具链与服务器实例
- 调用 embeddings、tokenize、lora-adapters 等 llama-server 端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: lmcpp – `llama.cpp`'s `llama-server` for Rust
> L12: - **Automated Toolchain** – Downloads, builds, and manages the `llama.cpp` toolchain with [`LmcppToolChain`].
> L21: - **Server Args** – *All* `llama-server` arguments implemented by [`ServerArgs`].

## 星数曲线

```mermaid
xychart-beta
    title "ShelbyJenkins/llm_client 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 253 --> 255
    line [254, 254]
```

2026-12-27 254 → 2026-12-30 254（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b0392d80fdb5` · [字段定义](../../DATASET.md)*
