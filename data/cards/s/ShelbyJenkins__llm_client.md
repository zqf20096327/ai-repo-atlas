# ShelbyJenkins/llm_client

⭐ 255 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ShelbyJenkins/llm_client) · 个人维护

**从 Rust 启动并管理 llama.cpp llama-server 的接口库**

Rust 库 lmcpp（原 llm_client），用于在 Rust 程序中启动 llama.cpp 的 llama-server：传入本地 GGUF 文件，首次运行时自动选择后端并缓存服务器二进制（默认下载 llama.cpp nightly b13805，可指定版本），提供补全、流式输出、分组嵌入、prompt 磁盘缓存与本地请求记录/按模型速率报告。附两个命令行工具（服务器 CLI 与工具链 CLI）。需要 Rust 1.92+ 和 C 编译器；源码构建还需 CMake 与 C++ 编译器。HTTP 默认仅回环且无 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Rust 启动/停止 llama-server 子进程，缓存服务器二进制供后续复用
- 支持流式补全、分组嵌入、reranking、slot 管理与 OpenAI/Anthropic 兼容端点
- 本地请求记录（JSONL 导出）与按模型的速度/延迟报告
- CPU/CUDA/Vulkan/Metal 后端自动选择与回退，平台矩阵明确列出

## 适用场景

- 在 Rust 应用中内嵌本地 GGUF 模型推理服务
- 用 CLI 管理与验证本地的 llama-server 二进制
- 记录并分析本地 LLM 调用的吞吐与延迟数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Run llama.cpp's `llama-server` from Rust.
> L27: Building lmcpp requires Rust 1.92 or newer and a C compiler. The default build
> L33: cargo add lmcpp@0.2

## 星数曲线

```mermaid
xychart-beta
    title "ShelbyJenkins/llm_client 星数(近 3 点)"
    x-axis ["2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 253 --> 256
    line [254, 255, 255]
```

2026-12-27 254 → 2027-01-02 255（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5a7fd6b25231` · [字段定义](../../DATASET.md)*
