# guoqingbao/xinfer

⭐ 367 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/guoqingbao/xinfer) · [官网](http://guoqingbao.github.io/xinfer/) · 个人维护 · 中文 README

**纯 Rust 实现的 LLM 推理服务器：无 Python 运行时即可本地部署**

xInfer 是一个以 Rust 编写的 LLM 推理引擎与服务器，提供 OpenAI/Anthropic 兼容 API、Chat UI、编码 agent 工作区与服务器监控。核心机制包括 Flash Attention/FlashInfer/CUDA Graphs、连续批处理、prefix caching、TurboQuant 2–4 bit KV cache 压缩、MTP 与 DFlash2 投机解码、MoE expert offloading、ISQ 在线量化，支持 CUDA 与 Metal 后端。安装方式为安装脚本、npm 包、Python 包（PyO3）或 Cargo/Docker 源码构建；GPU 推理依赖 NVIDIA 驱动（CUDA 13）与 Visual C++ 运行库（Windows）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 后端，运行不依赖 PyTorch 与 Python 运行时
- TurboQuant 2–4 bit KV cache 压缩，扩展上下文长度
- 支持 CUDA（Linux/Windows）与 Metal（macOS）后端
- OpenAI/Anthropic 兼容 API 与 MCP 工具调用

## 适用场景

- 在没有 Python 环境的服务器上部署 LLM 推理服务
- 在 24/32 GB 消费级 GPU 上运行 30B+ MoE 模型
- 为编码 agent 提供本地推理 API 与工作区
- 在 Apple Silicon 上做本地模型推理测试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L2:  Blazing-fast LLM inference in pure Rust. No PyTorch. No Python runtime. Just fast, portable, production-ready infer
> L13: |**🏭**|Production-ready|OpenAI/Anthropic-compatible APIs, coding agent, chat and server monitoring, MCP tool callin
> L223: The inference API binds to `0.0.0.0:8000` by default in all server modes. With `--agent`, Chat UI uses port 8001 a

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/xinfer 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 356 --> 368
    line [357, 359, 360, 362, 363, 364, 365, 364, 365, 366, 367]
```

2026-12-02 357 → 2026-12-31 367（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5508c9e2dda1` · [字段定义](../../DATASET.md)*
