# anthony-chaudhary/fak

⭐ 51 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/anthony-chaudhary/fak) · [官网](https://anthony-chaudhary.github.io/fak/showcase.html) · 个人维护

**零 Python 依赖的本地推理运行时：在自己硬件上运行模型并开放 API**

以 Go+CUDA 编写的推理运行时，通过 `fak up` 探测内存并选择模型档位，启动本地聊天并在 127.0.0.1:8080 提供 OpenAI 兼容 API；自动适配 Metal/CUDA/Vulkan/CPU 后端。提供带奇偶校验门控的热重载引擎开发回路（`fak engine dev`）、9 个 MCP 工具接口与 fail-closed 安全策略底线（LockedFloors）。限制：多 GPU 并行待实现，README 公布了多项修正后的基准数据与自身落后项。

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

- `fak up` 一条命令探测硬件并启动本地模型与 OpenAI 兼容 API
- 奇偶校验门控热重载：破坏输出一致性的引擎编辑自动回滚
- 9 个 MCP 工具与 SSE 诊断接口供 agent 操作引擎
- LockedFloors fail-closed 策略底线（zero_egress、tenant_isolation 等）

## 适用场景

- 在没有 Python 环境的机器上自托管 LLM 推理
- 让编码 agent 在运行中安全修改推理引擎
- 在 16 GB GPU 上常驻 128K 长上下文（NVFP4 KV 缓存）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: > **TL;DR:** fak is a zero-Python Go+CUDA runtime for AI models on your own hardware. It adds a parity-gated live-de
> L39: On macOS, Linux, and Windows, `fak up` probes system memory and picks a fitting model tier. It auto-selects the ava
> L73: fak is a zero-Python Go+CUDA inference runtime and Live-Dev Inference Engine Framework. AI agents are the primary d

## 星数曲线

```mermaid
xychart-beta
    title "anthony-chaudhary/fak 星数(近 8 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-20", "2026-11-26", "2026-12-02", "2026-12-06", "2026-12-10"]
    y-axis "stars" 46 --> 52
    line [47, 48, 49, 50, 51, 50, 51, 51]
```

2026-11-11 47 → 2026-12-10 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e88ecd06cda2` · [字段定义](../../DATASET.md)*
