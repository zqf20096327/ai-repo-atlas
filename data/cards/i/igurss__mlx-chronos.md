# igurss/mlx-chronos

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/igurss/mlx-chronos) · 个人维护

**Apple Silicon 上 MLX 本地推理引擎的标准化基准测试套件**

面向本地 LLM 推理场景的基准测试工具：对 Mac 上已运行的 OpenAI 兼容引擎端点执行固定测试协议，测量冷/缓存 TTFT、端到端吞吐、纯解码速度、系统 RAM 与 swap、macOS 热状态等指标，输出带加密签封与协议版本溯源的 JSON 结果，可本地对比或提交公开排行榜。要求目标引擎已在本地运行（本工具不启动引擎、不下载权重），拒绝 GGUF 与非 MLX 运行时。提供 CLI、终端向导与原生 SwiftUI macOS 应用三种使用方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一协议下测试 7 种 MLX 引擎（Ollama/oMLX/Rapid-MLX/vllm-mlx/mlx-lm/mlx-serve/LM Studio）
- 分离冷/缓存 TTFT 与请求吞吐/解码速度，并监测系统 RAM、swap 与热状态
- 结果带密码学签封、提示词哈希与服务版本溯源，支持 compare 对比与排行榜提交
- 提供 CLI、交互式向导与原生 SwiftUI macOS 应用，应用自动配置隔离 Python 运行时

## 适用场景

- 在 Apple Silicon Mac 上对比不同 MLX 推理引擎的延迟与吞吐表现
- 为公开排行榜生成可验证的本地推理基准结果
- 排查本地推理服务的缓存命中、内存压力与降频问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **Standardized benchmark suite, native macOS app, and community leaderboard for local MLX LLM inference on Apple Sil
> L78: `mlx-chronos` is a standardized benchmark tool for local LLM inference engines
> L22: - **7 Apple Silicon MLX engines, one protocol:** Benchmark **Ollama** (MLX), **oMLX**, **Rapid-MLX**, **vllm-mlx**,

## 星数曲线

```mermaid
xychart-beta
    title "igurss/mlx-chronos 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-09", "2026-12-23"]
    y-axis "stars" 23 --> 26
    line [25, 24, 25, 25]
```

2026-11-24 25 → 2026-12-23 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `59bff4738da3` · [字段定义](../../DATASET.md)*
