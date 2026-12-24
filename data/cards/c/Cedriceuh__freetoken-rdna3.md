# Cedriceuh/freetoken-rdna3

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Cedriceuh/freetoken-rdna3) · 个人维护

**在 AMD RX 7900 消费级 GPU 上运行大型 MoE 模型的本地推理服务器**

针对 RDNA3（ROCm）调优的 FreeToken MoE 引擎构建：在单卡或双卡 RX 7900 XTX/XT 上运行 Qwen4-35B-A3B、Qwen3.8-Flash-Next（125B）与 Mistral 5 Nano（95B）；专家权重驻留系统 RAM、GPU 保留常用部分，从而突破 VRAM 限制。提供 OpenAI 与 Anthropic 兼容的本地 API，支持工具调用、图像输入与多路并行会话（262k 上下文，最高 1M）。以 Docker 镜像分发，附带机器检查脚本与按卡型划分的 profile 及实测吞吐数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家权重驻留系统 RAM 的 CPU-GPU 混合推理，模型可大于卡上 VRAM
- OpenAI/Anthropic 兼容 API，可接入 OpenCode、Claude Code 等编码 agent
- NVFP4、EXL3、MXFP4 量化 checkpoint，各 profile 附实测读写速度与 RAM 占用
- 最多 4-6 路并行会话，注意力 K/V 移入 RAM 后单会话可达 1M token

## 适用场景

- 在 7900 XTX/XT 上本地运行 95B 级 MoE 模型供聊天应用调用
- 为 Claude Code、OpenCode 等编码 agent 提供本地 API 后端
- 处理 262k 以上长文档或多个并行 agent 会话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run big Mixture-of-Experts models on your own PC with one or two AMD Radeon RX 7900 XTX / XT cards.** You get a lo
> L10: It is a tuned build of the FreeToken MoE engine for RDNA3 (ROCm). These
> L94: |System|Linux x86_64 with the in-kernel `amdgpu` driver, and Docker. ROCm, PyTorch and the rest come inside the ima

## 星数曲线

```mermaid
xychart-beta
    title "Cedriceuh/freetoken-rdna3 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 14 --> 30
    line [15, 16, 17, 18, 20, 21, 23, 24, 26, 27, 28, 29, 29]
```

2026-11-25 15 → 2026-12-24 29（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c334171908ca` · [字段定义](../../DATASET.md)*
