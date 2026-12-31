# vllm-project/vllm-metal

⭐ 2,134 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/vllm-project/vllm-metal) · [官网](https://docs.vllm.ai/projects/vllm-metal) · 组织维护

**让 vLLM 在 Apple Silicon GPU 上运行的社区硬件插件**

vLLM 的硬件插件，使 vLLM 能在 Apple Silicon Mac 上以 MLX 为主计算后端运行，统一 MLX 与 PyTorch 到单一降低路径。架构上，上游 vLLM 提供 API 服务器、调度器与分页块管理器，mlx_lm 提供模型层，vllm-metal 负责请求感知注意力路径，包括分页 varlen 内核、M5 NAX prefill 与投机解码。要求 macOS 15 及以上且为 Apple Silicon；稳定版经 Homebrew 安装，开发版提供 curl 脚本安装且无需编译器。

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

- 以 MLX 为主要计算后端，统一 MLX 与 PyTorch 单一降低路径
- 通过 vLLM-Omni 支持文生图（SDXL）与双工音视频会话
- 睡眠模式在空闲时把内存归还给其他桌面应用
- 开发版安装无需编译器

## 适用场景

- 在 Apple Silicon Mac 上以 vLLM 提供本地模型服务
- 单台 Mac 上运行 27B 级模型
- 桌面推理时与其他应用共享内存并按需释放

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: vLLM Metal is a plugin that enables vLLM to run on Apple Silicon Macs using MLX as the primary compute backend. It u
> L27: Upstream vLLM supplies the API server, scheduler, and paged block manager; mlx_lm supplies the token-wise model lay
> L33: - macOS 15 (Sequoia) or later, on Apple Silicon

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-metal 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2021 --> 2144
    line [2031, 2036, 2046, 2049, 2057, 2060, 2072, 2076, 2078, 2081, 2083, 2089, 2091, 2097, 2098, 2100, 2104, 2107, 2110, 2119, 2121, 2123, 2126, 2130, 2134]
```

2026-12-02 2,031 → 2026-12-31 2,134（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b34573b06e7c` · [字段定义](../../DATASET.md)*
