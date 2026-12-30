# wild-edge/wildedge-python

⭐ 17 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/wild-edge/wildedge-python) · [官网](https://wildedge.dev) · 组织维护

**ML 推理监控 SDK：追踪延迟、token 用量与硬件状态**

用于监控本地与远程 ML 推理的 Python SDK 与 CLI：通过一条命令插桩既有应用，或在代码中初始化，追踪延迟、首 token 时间、吞吐、token 用量、错误、模型元数据与本地硬件上下文（热状态、加速器使用、CPU 降频）。覆盖 llama.cpp、MLX、Transformers 等本地推理库及 OpenAI/Anthropic API 客户端，支持跨模型 trace/span、模型下载溯源、离线持久化与远程配置下发；未显式启用时不上传提示词与输出。通过 PyPI 安装，上报需注册获取 DSN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令插桩 llama.cpp/Transformers/MLX 等本地推理库与 OpenAI/Anthropic 客户端
- 追踪延迟、首 token 时间、吞吐、token 用量、错误与硬件上下文（热状态/CPU 降频）
- 跨本地与云模型的 trace/span 工作流追踪及 SQL 查询分析
- 隐私设计：默认不上传原始输入输出，需显式开启 attachments

## 适用场景

- 监控本地设备上运行的 LLM/视觉/语音模型推理性能与错误
- 追踪一个工作流中本地模型与云 API 调用的分步耗时
- 统计各模型的小时级推理量

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L11: Monitor local and remote ML inference from Python. Track latency, token usage,
> L15: Instrument supported libraries with one command, or add tracking in your code.
> L112: **Local inference:** llama.cpp, Transformers, MLX-LM, ONNX Runtime, PyTorch,

## 星数曲线

```mermaid
xychart-beta
    title "wild-edge/wildedge-python 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-30 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7a188ece8627` · [字段定义](../../DATASET.md)*
