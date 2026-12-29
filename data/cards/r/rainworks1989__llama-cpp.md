# rainworks1989/llama-cpp

⭐ 438 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/rainworks1989/llama-cpp) · [官网](https://rainworks1989.github.io/llama-cpp/) · 个人维护

**本地运行 LLM 的 C/C++ 推理引擎 Windows 参考页**

本仓库是 llama.cpp 的 Windows 10/11 参考页与下载入口，MIT 许可。llama.cpp 为在 CPU 和 GPU 上本地运行 LLM 的 C/C++ 推理引擎，支持 GGUF 量化模型，提供 llama-server HTTP API 服务 chat/completions 请求，并提供 llama-cli 与预构建 Windows 二进制。页面以用户访谈形式呈现典型工作流：预构建版本、放置 GGUF 文件、用 llama-server 与 llama-cli 验证加载与生成速度、通过日志调整上下文与量化级别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama-server 提供本地 HTTP API 服务 chat 与 completions
- 支持 GGUF 量化模型，可切换量化级别（如 Q4_K_M）
- 提供 Windows 预构建版本，无需自行编译
- llama-cli 可加载模型并测试生成

## 适用场景

- 在 Windows 工作站本地运行量化 LLM 做文档搜索与批量摘要
- 为内部团队工具提供本地 chat API 端点
- 不使用云服务、无云账单的本地推理部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  Llama Cpp - local LLM inference, GGUF quantized models, CPU and GPU, llama-server API
> L19: A backend developer at a small logistics firm, running Llama Cpp on a Windows workstation for about two years. The 

## 星数曲线

```mermaid
xychart-beta
    title "rainworks1989/llama-cpp 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 8 --> 477
    line [47, 174, 255, 367, 438, 438]
```

2026-12-24 47 → 2026-12-29 438（+391）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6ca30a20a9b2` · [字段定义](../../DATASET.md)*
