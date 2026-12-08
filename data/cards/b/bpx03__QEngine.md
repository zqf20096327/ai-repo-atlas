# bpx03/QEngine

⭐ 158 · Cuda · MIT · 推送 2026-12-07 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**面向 RTX 3090 级 GPU 的本地 LLM 推理引擎与 OpenAI/Anthropic 兼容服务器**

C++/CUDA 编写的本地推理引擎，引擎编译为共享库，由 Python 服务器加载并提供 OpenAI 与 Anthropic 兼容 API、工具调用、结构化输出、调度与缓存。一张服务器可服务七个模型（Qwen 系、DeepSeek-V4.1-Flash、GLM-5.3-Flash、gpt-oss-120B 等），权重与量化文件来自 Hugging Face 仓库，各模型页给出所需卡数与主机内存。基准数据在作者单机（3×RTX 3090）上测得；运行需 Linux、NVIDIA 驱动与 CUDA 13.1，服务器本身无 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个服务器通过 OpenAI/Anthropic 兼容 API 服务七个模型
- C++/CUDA 引擎编译为共享库，Python 服务器处理 API、工具调用与缓存
- 提供 Docker 镜像（含 vision 变体）与源码构建两条安装路径
- 监控仪表盘、/api/stats 与 Prometheus /metrics

## 适用场景

- 在多张 RTX 3090 上本地运行大模型并通过 API 提供服务
- 为 Claude Code 等 agent 客户端提供本地兼容端点
- 按卡数（1-4+）选择不同模型与并行模式部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: QEngine is an open-source (MIT) inference engine for six models on NVIDIA RTX 3000, 4000 and 5000 series cards, with
> L10: nothing extra to install or set for any of them (tuned on the RTX 3090). One server serves any of them through an
> L12: C++/CUDA engines are built as shared libraries; the Python server loads them and handles the API, tool calls,

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 15 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 64 --> 130
    line [69, 71, 74, 77, 78, 82, 85, 87, 89, 90, 91, 93, 107, 125, 125]
```

2026-11-16 69 → 2026-12-08 125（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f5ec1d487d01` · [字段定义](../../DATASET.md)*
