# Iturintel/qix

⭐ 117 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Iturintel/qix) · [官网](https://iturintel.github.io/qix/) · 组织维护

**自调优 GPU 的 LLM 推理引擎，一条命令启动推理服务**

qix 是本地 LLM 推理引擎：启动时读取 GPU 与 checkpoint，自动选择并行布局、KV cache 容量、CUDA graph 尺寸，并按 GPU 代际从 FlashInfer、FlashMLA、CUTLASS、DeepGEMM 及自有 CUDA/Triton 内核中逐层挑选内核。调度器、分页 KV 管理、批处理与 HTTP 服务在 C++ 中运行，Python 仅执行模型前向。提供 OpenAI 兼容 API，支持流式输出、工具调用、结构化输出与 /metrics。需 Linux x86_64 与 Ampere 及之后的 NVIDIA GPU。README 声明为早期开源版本，每条服务规则标注测量来源或 UNMEASURED。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- qix-serve 一条命令探测 GPU 与 checkpoint，自动生成并行布局与 KV cache 配置，--dry-run 可打印计划
- 按 GPU 代际逐层选择内核：FlashInfer、FlashMLA、CUTLASS、DeepGEMM 及自有 CUDA/Triton 内核
- OpenAI 兼容 HTTP API，现有客户端可直接连接，支持流式、工具调用与结构化输出
- 提供 Docker、Helm/K8s、安装脚本、deb/rpm、pip/uv、云镜像等多种部署通道

## 适用场景

- 在自有 NVIDIA GPU 服务器上部署并服务开源大模型
- 为 coding-agent 会话场景提供高并发推理服务
- 不手动调参，一条命令获得针对本机 GPU 的内核与并行配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **qix** tunes itself to your GPU, layer by layer. One command, `qix-serve`, reads your GPUs and the checkpoint,
> L34: - **Existing clients work.** OpenAI chat and completions, streaming, tool calls, structured output and `/metrics`.

## 星数曲线

```mermaid
xychart-beta
    title "Iturintel/qix 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 93 --> 119
    line [95, 101, 105, 107, 109, 111, 115, 117, 117]
```

2026-12-03 95 → 2026-12-21 117（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `247b4011ea10` · [字段定义](../../DATASET.md)*
