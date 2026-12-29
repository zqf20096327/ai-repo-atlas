# tenstorrent/vllm-tt-plugin

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/tenstorrent/vllm-tt-plugin) · 组织维护

**在 Tenstorrent 硬件上运行 vLLM 推理的后端插件**

通过 vLLM 标准插件机制接入的 Tenstorrent 平台后端，使 vLLM 能在 Tenstorrent 硬件上执行离线推理与 OpenAI 兼容服务，无需修改 vLLM 核心；安装 tt-metal 环境后通过脚本从源码构建 vLLM 0.34.0 并安装插件，vLLM 在 ttnn 可导入时自动发现 TT 平台。架构涵盖调度、数据/张量/流水线并行、chunked prefill、前缀缓存、投机解码与 RDMA KV 迁移；不支持 LoRA 与多主机 MPI 数据并行。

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

- 通过 vLLM 标准插件机制接入，无需修改 vLLM 核心
- 提供 OpenAI 兼容 API 服务与离线推理
- 支持 chunked prefill、前缀缓存、投机解码与结构化输出
- Blackhole 硬件上支持基于 RDMA 的 prefill/decode 分离

## 适用场景

- 在 Tenstorrent 硬件上部署 LLM 推理服务
- 以 OpenAI 兼容 API 对外提供模型服务
- 在 TT 平台上测试数据并行与投机解码等 vLLM 特性

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # `vllm-tt-plugin` – Tenstorrent Backend Plugin for vLLM
> L3: `vllm-tt-plugin` enables offline inference and OpenAI-compatible serving of large language and
> L6: The plugin integrates through vLLM's standard plugin mechanism, without requiring changes to

## 星数曲线

```mermaid
xychart-beta
    title "tenstorrent/vllm-tt-plugin 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-03", "2026-12-18", "2026-12-29"]
    y-axis "stars" 10 --> 21
    line [18, 20, 11, 12, 12]
```

2026-11-06 18 → 2026-12-29 12（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a4b7decd598d` · [字段定义](../../DATASET.md)*
