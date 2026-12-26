# sudoingX/qwen4-35b-mtp

⭐ 45 · Shell · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/sudoingX/qwen4-35b-mtp) · 个人维护

**在 llama.cpp 中开启 Qwen4 MTP 头提升本地解码速度的脚本集**

围绕 unsloth 的 Qwen4-35B-A3B GGUF 内置多 token 预测（MTP）头的使用仓库：通过两个 llama.cpp 启动参数启用推测解码，作者在 RTX 3090、RTX 5090 laptop、Strix Halo、RTX 3060、Tesla V100 上记录配对 A/B 速度表。提供 serve.sh（启动前检查引擎/模型/显存、OOM 时自动下调窗口）、probe.py 与 depth.py 测速脚本，输出 OpenAI 兼容 API。要求 llama.cpp b12969 及以上、24 GB 显存或 128 GB 统一内存等条件。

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

- 两个 llama.cpp 参数（--spec-type draft-mtp --spec-draft-n-max）启用 GGUF 内置 MTP 头
- serve.sh 启动前自检、显存不足时按 4,096 token 步进下调窗口
- 配对 A/B 测速脚本 probe.py 与 depth.py，开放社区提交速度表
- 覆盖 CUDA、Vulkan、ROCm 后端及统一内存机型

## 适用场景

- 在本地 GPU 上以更高解码速度运行 Qwen4-35B-A3B
- 为自己的显卡测 MTP 开/关的 A/B 数据并贡献到速度表
- 在 128 GB 统一内存设备上跑满 1M token 窗口

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Two llama.cpp flags turn on the multi-token-prediction head that already ships inside unsloth's Qwen4-35B-A3B GGUF. 
> L5: `serve.sh` starts it with the measured config and checks the engine, the model and the VRAM before and after the sta
> L59: ## Run it

## 星数曲线

```mermaid
xychart-beta
    title "sudoingX/qwen4-35b-mtp 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 26 --> 46
    line [27, 29, 32, 33, 32, 33, 35, 36, 45]
```

2026-12-10 27 → 2026-12-26 45（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2ee07df2bc96` · [字段定义](../../DATASET.md)*
