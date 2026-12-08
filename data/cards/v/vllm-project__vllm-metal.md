# vllm-project/vllm-metal

⭐ 2,060 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/vllm-project/vllm-metal) · [官网](https://docs.vllm.ai/projects/vllm-metal) · 组织维护

**让 vLLM 在 Apple Silicon Mac GPU 上运行的社区硬件插件**

vLLM 的硬件插件，使 vLLM 通过 MLX 计算后端在 Apple Silicon Mac 上运行，统一 MLX 与 PyTorch 到单一 lowering 路径。架构上，上游 vLLM 提供 API server、调度器与分页块管理器，mlx_lm 提供逐 token 模型层，本插件负责请求感知的注意力路径（分页 varlen kernel、M5 NAX prefill、投机解码）。要求 macOS 15 及以上 Apple Silicon；提供 Homebrew 稳定版与 curl 脚本开发版两种安装方式，模型支持列表见文档矩阵。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MLX 为主计算后端，统一 MLX 与 PyTorch 到单一 lowering 路径
- 实现请求感知注意力路径：分页 varlen kernel、M5 NAX prefill、投机解码
- 通过 vLLM-Omni 支持文生图（SDXL）与双工音视频对话
- 睡眠模式可将空闲模型服务内存归还其他应用

## 适用场景

- 在 Mac 上本地部署和提供 LLM 服务
- 让 vLLM API server 调度器跑在 Apple Silicon GPU 上
- 在桌面环境运行本地模型并管理内存占用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: vLLM Metal is a plugin that enables vLLM to run on Apple Silicon Macs using MLX as the primary compute backend. It u
> L26: Upstream vLLM supplies the API server, scheduler, and paged block manager; mlx_lm supplies the token-wise model lay
> L40: - **Stable release:** Install with Homebrew, then run `vllm` without activating an environment.

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-metal 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1964 --> 2065
    line [1972, 1981, 1984, 1991, 1994, 1996, 1995, 1999, 2001, 2003, 2008, 2011, 2014, 2016, 2022, 2027, 2028, 2030, 2031, 2036, 2046, 2049, 2057, 2057]
```

2026-11-08 1,972 → 2026-12-08 2,057（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0d28fa9f0843` · [字段定义](../../DATASET.md)*
