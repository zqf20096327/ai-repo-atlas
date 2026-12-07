# anthony-chaudhary/fak

⭐ 51 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/anthony-chaudhary/fak) · [官网](https://anthony-chaudhary.github.io/fak/showcase.html) · 个人维护

**Go+CUDA 本地推理运行时，供 AI 代理作为开发者与运维者操作**

fak 是一个零 Python 依赖的 Go+CUDA 推理运行时与 Live-Dev 引擎框架：`fak up`/`fak serve` 在本地或单节点提供 OpenAI 兼容 API，自动探测 Metal/CUDA/Vulkan/CPU 加速器；`fak engine dev` 为编码代理提供 parity 门控的热重载 MCP 回路，含 SHA-256 内容哈希监听与自动回滚；LockedFloors 提供人主控的 fail-closed 策略底线（隔离、零外联、租户隔离、签名回执）。README 公布了与 llama.cpp 的基准对比及已发布限制（单流损失、多 GPU TP/PP 未完成等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Go+CUDA 推理运行时，提供 OpenAI 兼容 API，自动选择 Metal/CUDA/Vulkan/CPU
- 面向代理的 9 工具 MCP 界面，parity 门控热重载与自动回滚
- LockedFloors fail-closed 策略底线：quarantine、zero_egress、tenant_isolation、signed_receipts
- NVFP4/FP8 KV cache 使 16 GB RTX 5080 承载 128K 上下文

## 适用场景

- 在本地或单节点 GPU 上自托管运行小模型推理
- 让编码代理通过 MCP 安全地修改与热重载推理引擎
- 在显存受限的 GPU 上运行长上下文推理

## 场景标签

`推理引擎` `编码 Agent` `模型量化` · 领域:编码与开发

## 证据(README 行号)

> L5: **A zero-Python Go+CUDA inference runtime and Live-Dev Engine Framework.**
> L9: `fak` is a Live-Dev Inference Engine Framework where AI agents are the primary developer and operator, and human eng
> L19: On macOS, Linux, and Windows, `fak up` probes system memory and picks a fitting model tier. It auto-selects the ava

## 星数曲线

```mermaid
xychart-beta
    title "anthony-chaudhary/fak 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-20", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 41 --> 52
    line [42, 47, 48, 49, 50, 51, 50, 51, 51]
```

2026-11-07 42 → 2026-12-07 51（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9f28ec82f861` · [字段定义](../../DATASET.md)*
