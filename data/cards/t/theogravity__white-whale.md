# theogravity/white-whale

⭐ 13 · LiveScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/theogravity/white-whale) · 个人维护

**Rust+CUDA 推理引擎：双 RTX PRO 6000 上服务 DeepSeek 4.1 Flash**

以 Rust 与 CUDA 从零实现的推理引擎，面向 DeepSeek V4.1 Flash 1214（EXL3 3bpw 量化包），针对两块 NVIDIA RTX PRO 6000 Blackwell GPU 调优。支持长上下文（至约 400k token）、并发会话、前缀缓存、RAM/磁盘 KV 卸载，以及模型自带视觉编码器的图像输入。以 Docker 镜像（内含 CUDA 运行时）分发，提供实时仪表盘；README 附带与 vLLM 部署在固定硬件与相同 checkpoint 下的基准测试表，并列出 vLLM 占优的场景。硬件门槛高：需指定双卡、约 520 GiB NVMe、256 GB RAM（已测配置）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接提供 Anthropic Messages、OpenAI Chat Completions 与 Responses 兼容 API
- 支持长上下文、并发会话、前缀缓存与 RAM/磁盘 KV 卸载
- 通过模型视觉编码器读取图像输入并随提示词缓存
- 附带与 vLLM 对比的解码吞吐、prefill、TTFT 等基准数据及方法说明

## 适用场景

- 在双 RTX PRO 6000 工作站上本地部署 DeepSeek 4.1 Flash 1214
- 为需要 OpenAI/Anthropic 兼容接口的客户端工具提供本地推理后端
- 处理数十万 token 级长上下文与多会话并发请求

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: White Whale is a ground-up Rust and CUDA inference engine for DeepSeek V4.1 Flash 1214, Diffbot EXL3 3bpw, tuned for
> L11: - **APIs:** it serves the Anthropic Messages, OpenAI Chat Completions and OpenAI Responses APIs plus DeepSeek-compa
> L149: ## Run

## 星数曲线

```mermaid
xychart-beta
    title "theogravity/white-whale 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 5, 10, 12, 13, 13]
```

2026-12-18 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8f4bcaabe32d` · [字段定义](../../DATASET.md)*
