# Chleba/breadgin

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Chleba/breadgin) · 个人维护

**Rust+CUDA 推理引擎，在 Ampere/Blackwell GPU 上服务三个模型家族**

以 Rust 编写、编译为单一二进制的 LLM 推理引擎，针对 sm_80 与 sm_120 生成原生 SASS 内核，无 Python 运行时。启动时从 --model-dir 自动识别 GLM-5.3-Flash、NemoChonk-Nano-95B、Qwen4-35B-A3B 三个模型家族，对外提供 OpenAI 兼容的 HTTP/SSE API（chat/completions、completions、LoRA 等）。支持投机解码、多 GPU 流水线/副本并行、前缀缓存、最高 1M 上下文的 KV 自动分配，并内置自包含的实时 Web 仪表盘与 3D 架构查看器。安装需 Linux x86_64、CUDA Toolkit 12.x/13.x、Rust 工具链，通过 install.sh 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 Python 单二进制，原生 sm_80/sm_120 SASS 内核
- OpenAI 兼容 HTTP/SSE API，含流式工具调用与 LoRA 接口
- 支持 DFlash2/MTP 等投机解码与无损输出
- 自包含 Web 仪表盘：GPU 遥测、MoE 热力图、LoRA 热切换监控

## 适用场景

- 在 4× Ampere GPU 上本地部署 MoE 大模型并暴露 OpenAI 兼容接口
- 在 RTX 5090 等 sm_120 显卡上运行 W4A16 MoE 模型
- 通过仪表盘监控多 GPU 流水线的吞吐与 KV 使用情况
- 对编码 agent 工作负载利用多轮前缀缓存降低 TTFT

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Native Rust + CUDA inference engine for Ampere (`sm_80`) & Blackwell (`sm_120`).**
> L16: - **Zero Python runtime:** A single compiled `breadgin` binary with native `sm_80` / `sm_120` SASS cubins (`cuobjdu

## 星数曲线

```mermaid
xychart-beta
    title "Chleba/breadgin 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 12
    line [7, 8, 9, 11, 11]
```

2026-12-25 7 → 2027-01-02 11（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2d09cf252357` · [字段定义](../../DATASET.md)*
