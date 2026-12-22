# spicy-lemonade/zest-cli

⭐ 27 · Python · 推送 2026-12-03 · [GitHub](https://github.com/spicy-lemonade/zest-cli) · 组织维护

**Mac 上离线运行的本地小模型：自然语言转 shell 命令**

Zest CLI 在 macOS 本地运行一个经 SFT 与 DPO 训练的 Qwen3.5-9B 模型（GGUF Q5_K_M，约 6.6GB），将自然语言翻译为 shell 命令，推理通过内置 llama.cpp 引擎进行，可离线运行、无需 API key，使用 Mac 内置 GPU（Metal）并有 CPU 回退。仅支持 macOS。适用于单条请求式命令生成，作者注明多步复合请求效果较差。README 另含团队训练基础设施（GCP/GCS、Terraform 等）说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 llama.cpp 引擎与量化 GGUF 模型（约 6.6GB），无需额外安装
- 本地 Metal GPU 推理，自动 CPU 回退，无需独立显卡
- 约 74,000 真实样本 SFT 训练并经 DPO 对齐
- 无云依赖、无遥测、查询不离开设备

## 适用场景

- 用自然语言生成网络/端口查看命令
- 从对话描述生成 Git 查询命令
- 快速生成磁盘用量等系统管理命令

## 场景标签

`推理引擎` `模型量化` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Zest CLI translates natural language into shell commands using a local small language model. MacOS only.
> L31: Zest CLI runs a single model, Qwen3.5-9B, fine-tuned for natural language to CLI translation with supervised fine-t

## 星数曲线

```mermaid
xychart-beta
    title "spicy-lemonade/zest-cli 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-23 27 → 2026-12-22 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f19381e24f3d` · [字段定义](../../DATASET.md)*
