# ProjectDMX/BigRabbit

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ProjectDMX/BigRabbit) · [官网](https://projectdmx.github.io/) · 组织维护

**单消费级 GPU 上并行运行多个 AI Agent 的白盒推理引擎**

面向本地运行的 LLM 推理引擎：在单张消费级 NVIDIA GPU 上以动态 right-sized batching 支持多 Agent 并发推理与多路对话，实时展示 Agent 内部推理过程（br monitor 显示吞吐与显存）。内置 SafeServe 安全监控：缓存探针信号、用注意力追踪工具调用来源、对被标记的调用请求用户审批，自称降低攻击成功率并控制误拦截与解码开销。支持 Qwen/GLM 系列 MoE 模型的 BF16/FP8/NVFP4/GGUF 等权重格式与自研量化格式。提供脚本安装与源码构建两条路径，需 Linux x86-64 与 CUDA 13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单消费级 GPU 上多 Agent 并发推理（RTX 5090 上给出并发 tok/s 数据）
- SafeServe 白盒安全监控：探针信号 + 注意力溯源 + 工具调用审批/回放
- 支持 BF16、FP8、NVFP4、GGUF 及自研 bigrabbit-2bit 等量化格式
- 提供 DSH Web 界面用于对话与监控

## 适用场景

- 在本地 GPU 上同时运行多个 AI Agent 处理复杂工作流
- 对 Agent 的工具调用进行审批与安全监控
- 在受限显存下运行量化 MoE 模型并实时查看吞吐与显存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: BigRabbit — White-Box Serving for Local AI
> L23: Linux x86-64 · NVIDIA Ampere or newer · CUDA 13 · Memory guide · Image inputs
> L44: BigRabbit delivers **SOTA single-request performance** and uses dynamic right-sized batching to **maximize throughp
> L82: source <(curl -fsSL https://github.com/ProjectDMX/BigRabbit/releases/latest/download/install.sh) --yes

## 星数曲线

```mermaid
xychart-beta
    title "ProjectDMX/BigRabbit 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 42
    line [20, 32, 33, 35, 38, 40, 40]
```

2026-12-21 20 → 2026-12-31 40（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `79dace72411d` · [字段定义](../../DATASET.md)*
