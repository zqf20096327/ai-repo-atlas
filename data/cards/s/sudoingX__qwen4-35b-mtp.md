# sudoingX/qwen4-35b-mtp

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/sudoingX/qwen4-35b-mtp) · 个人维护

**让 llama.cpp 打开 Qwen4-35B MTP 头的本地推理加速脚本与基准**

围绕 llama.cpp 两个 flags（--spec-type draft-mtp / --spec-draft-n-max）的实测配方仓库：启用 unsloth GGUF 内置的多 token 预测头，在 RTX 3090、RTX 5090 笔记本与 AMD Strix Halo（Vulkan）上测得 1.45-2x 的解码加速，附 1M 窗口深度位置的提升数据。仓库提供 serve.sh（启动前检查 llama-server、模型分片与显存，OOM 时自动降窗重试）、probe.py 与 depth.py 测速脚本，维护跨显卡的配对 A/B 速度表，并通过 llama-server 提供 OpenAI 兼容 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 llama.cpp flags 启用 GGUF 内置 MTP 头，无需单独 draft 文件
- serve.sh 启动前自检引擎/模型/显存，OOM 自动缩减窗口并降级 -bs
- probe.py/depth.py 配对 A/B 测速，接受社区 PR 扩充速度表
- 在 CUDA/Vulkan/ROCm 后端与多厂商显卡上均可运行

## 适用场景

- 本地部署 Qwen4-35B-A3B 时提升长上下文解码速度
- 在自家显卡上复现 MTP 开关的 A/B 基准并提交数据
- 给聊天 UI 或 agent 提供 OpenAI 兼容的本地推理端点

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Two llama.cpp flags turn on the multi-token-prediction head that already ships inside unsloth's Qwen4-35B-A3B GGUF. 
> L5: `serve.sh` starts it with the measured config and checks the engine, the model and the VRAM before and after the sta
> L49: ## Run it

## 星数曲线

```mermaid
xychart-beta
    title "sudoingX/qwen4-35b-mtp 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 26 --> 34
    line [27, 29, 32, 33, 32, 33, 33]
```

2026-12-10 27 → 2026-12-19 33（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `cd91e552182a` · [字段定义](../../DATASET.md)*
