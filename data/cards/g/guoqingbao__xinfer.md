# guoqingbao/xinfer

⭐ 366 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/guoqingbao/xinfer) · [官网](http://guoqingbao.github.io/xinfer/) · 个人维护 · 中文 README

**纯 Rust 实现的 LLM 推理引擎：免 PyTorch/Python 运行模型服务**

用 Rust 编写的 LLM 推理运行时，去除 PyTorch 与 Python 运行时依赖，核心调度与注意力逻辑以少于 5000 行 Rust 实现。默认启动 OpenAI 兼容 API 服务器（端口 8000），亦可启动内置 ChatGPT 风格 Web UI（端口 8001）；支持连续批处理、前缀缓存、KV 缓存 2–4 bit 压缩（TurboQuant）、推测解码（MTP/DFlash2）、MoE 专家卸载、多节点张量并行与 PD 分离，以及 MCP 工具调用与结构化输出。支持 CUDA 与 Metal 后端，可运行多模态模型。提供 DEB/Python 包安装脚本、npm 包、Cargo 与 Docker 构建途径。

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

- OpenAI/Anthropic 兼容 API 与内置 ChatGPT 风格 Web UI
- TurboQuant KV 缓存压缩（2–4 bit），最高 4.7× 上下文扩展
- 支持推测解码、MoE 专家卸载、多节点张量并行与 PD 分离
- MCP 工具调用、llguidance 结构化输出、多模态模型运行

## 适用场景

- 在消费级 GPU 上部署 30B+ 模型并扩展上下文长度
- 为应用提供 OpenAI 兼容的本地推理 API 服务
- 在无 Python 运行时的环境中部署模型推理
- 跨多台机器分布式运行超大 MoE 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  Blazing-fast LLM inference in pure Rust. No PyTorch. No Python runtime. Just fast, portable, production-ready infer
> L13: |**🏭**|Production-ready|OpenAI/Anthropic-compatible APIs, built-in ChatGPT-style Web UI, MCP tool calling, structur

## 星数曲线

```mermaid
xychart-beta
    title "guoqingbao/xinfer 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 355 --> 367
    line [356, 357, 359, 360, 362, 363, 364, 365, 364, 365, 366, 366]
```

2026-11-27 356 → 2026-12-26 366（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `adc118da91e0` · [字段定义](../../DATASET.md)*
