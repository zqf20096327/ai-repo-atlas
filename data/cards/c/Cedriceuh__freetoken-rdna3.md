# Cedriceuh/freetoken-rdna3

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Cedriceuh/freetoken-rdna3) · 个人维护

**在 AMD RX 7900 显卡上本地运行大型 MoE 模型的推理服务器**

FreeToken MoE 引擎针对 RDNA3（ROCm）的调优构建，在一张或两张 AMD RX 7900 XTX/XT 上运行 35B-280B 参数的 MoE 模型（Qwen4-35B-A3B、Qwen3.8-Flash-Next、ERNIE 5.5 Flash Preview）。专家权重驻留系统内存、GPU 保留常用专家，超出显存的模型可运行。提供 OpenAI 与 Anthropic 兼容 API，支持工具调用与多路并行会话。仅支持 Linux x86_64 + Docker 部署，README 提供各档位内存占用与速度的实测数据，部分 profile 标注未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地服务器提供 OpenAI 与 Anthropic 兼容 API，支持工具调用
- 专家权重驻留系统 RAM，模型可超出显卡显存运行
- --check 检测机器并推荐适配 profile 与内存占用
- 最多 4-6 路并行会话，单会话最长 1M token 上下文

## 适用场景

- 在 AMD 显卡上本地运行大型 MoE 模型
- 为 OpenCode、Claude Code 等编码 agent 提供本地 API 后端
- 处理超长文档输入（262k-1M token 上下文）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: It is a tuned build of the FreeToken MoE engine for RDNA3 (ROCm). These
> L94: |System|Linux x86_64 with the in-kernel `amdgpu` driver, and Docker. ROCm, PyTorch and the rest come inside the ima
> L6: XTX / XT cards.** You get a local server with an OpenAI- and Anthropic-compatible API: chat apps, coding agents

## 星数曲线

```mermaid
xychart-beta
    title "Cedriceuh/freetoken-rdna3 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 13 --> 29
    line [14, 15, 16, 17, 18, 20, 21, 23, 24, 26, 27, 28, 28]
```

2026-11-20 14 → 2026-12-19 28（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f60f6b4d5d94` · [字段定义](../../DATASET.md)*
