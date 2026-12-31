# XuanzhengZhou/qwen4-35b-a3b-5060ti

⭐ 9 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/XuanzhengZhou/qwen4-35b-a3b-5060ti) · 个人维护 · 中文 README

**在 RTX 5060 Ti 16GB 上一键本地部署 Qwen4-35B 并提供 API**

一个部署脚本仓库：用 Basalt NVFP4 运行时在单张 16GB 显存的 RTX 5060 Ti 上运行 Qwen4-35B-A3B（MoE，3B 激活），机制为热/冷专家在显存与内存间自适应换入、KV int8、DFlash 2 投机解码，最高支持 1M 上下文。对外提供 OpenAI 与 Anthropic 兼容 API 及 Web UI。脚本按内存自动选 lite/standard/full 三档，带体检、基准、并发切换、systemd 自启与卸载命令。限制：仅支持 Blackwell sm_120 架构 GPU，需 Ubuntu 24.04（glibc ≥ 2.38），仓库不含权重与二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1M 上下文、NVFP4 权重、DFlash 2 投机解码的本地推理栈
- OpenAI / Anthropic 兼容 API 与 Web UI（端口 8091）
- install.sh 一键体检、下载（支持 ModelScope/hf-mirror 换源与断点续传）、选档
- lite/standard/full 三档配置与并发槽位切换脚本

## 适用场景

- 个人本地编码助手/长文档问答，数据不出本机
- 在 16GB 消费级显卡上跑 35B 级 MoE 模型
- 2–4 个 Agent/客户端同时接入本地 API

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4: > 对外提供 OpenAI / Anthropic 兼容 API。三条命令开箱即用。
> L85: 对比 vLLM / SGLang：它们当然更强，但在这张 16 GB 卡上跑 35B 需要 3-bit 级量化、CPU offload 和大量调参。
> L91: ## 硬件与系统要求

## 星数曲线

```mermaid
xychart-beta
    title "XuanzhengZhou/qwen4-35b-a3b-5060ti 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 10
    line [5, 6, 7, 9, 8, 9, 9]
```

2026-12-18 5 → 2026-12-31 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f183826ea61f` · [字段定义](../../DATASET.md)*
