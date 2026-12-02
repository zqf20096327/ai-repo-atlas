# anthony-chaudhary/fak

⭐ 50 · Go · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/anthony-chaudhary/fak) · [官网](https://anthony-chaudhary.github.io/fak/showcase.html) · 个人维护

**本地编码模型运行时：在自己电脑上跑模型并通过网关安全接入编码 agent**

本地推理运行时：在本机运行模型，提供 OpenAI 兼容 API（127.0.0.1:8080）与交互式 you> 提示符；`fak up` 自动探测内存选模型档位并自动选择加速后端（Metal/CUDA/Vulkan/CPU）。可通过网关路由编码 agent，默认 `default_open` 策略，或提供 `fail_closed` 只读策略清单以允许读、阻止写。使用 Go+CUDA 单二进制、零 Python；在 Blackwell GPU 上提供 NVFP4/FP8 KV cache（opt-in）。README 附与 llama.cpp 及其 fork 的自测基准，并注明部分限制（如 16K f16 KV 的缓存上限、32K eval 通过率）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容本地 API 网关，可对编码 agent 强制只读（fail_closed）策略
- 自动探测内存与加速器（Metal/CUDA/Vulkan/CPU）并匹配模型档位
- Go+CUDA 零 Python 单二进制，Blackwell 上支持 NVFP4/FP8 全局 KV cache
- GGUF 文件直接 serve（--engine inkernel --backend cuda）

## 适用场景

- 在本地运行编码模型并保持 prompt 不出本机
- 给编码 agent 接一个只读安全策略的本地推理网关
- 在消费级 Blackwell GPU 上以 NVFP4 KV 跑长上下文推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: fak is a local coding runtime.
> L7: coding agent through fak’s gateway to enforce a structural safety floor by default
> L11: > **TL;DR:** Install `fak`, run `fak up` to start a local coding model with an interactive `you>` prompt, or route 
> L20: Silicon, CUDA or Vulkan on Linux and Windows, or CPU) and serves an
> L21: OpenAI-compatible API on `127.0.0.1:8080`.

## 星数曲线

```mermaid
xychart-beta
    title "anthony-chaudhary/fak 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-20", "2026-11-26", "2026-12-02"]
    y-axis "stars" 41 --> 52
    line [43, 44, 42, 47, 48, 49, 50, 51, 50]
```

2026-10-30 43 → 2026-12-02 50（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `63d873c058bd` · [字段定义](../../DATASET.md)*
