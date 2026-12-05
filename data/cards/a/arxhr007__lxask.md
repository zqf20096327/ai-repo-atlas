# arxhr007/lxask

⭐ 270 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/arxhr007/lxask) · [官网](https://arxhr007.github.io/lxask/) · 个人维护

**本地离线 Linux 命令助手：1.5B 模型生成并自校验命令**

Rust 编写的 Linux 命令行助手，内置经 LoRA 与强化学习微调的 Qwen2.5-Coder-1.5B 模型（GGUF，llama.cpp），将自然语言请求转为 shell 命令。安装后完全离线运行，约 1.1 GB 磁盘、峰值约 1.3 GB 内存，无需 GPU。每条命令会对照 man pages 与 tldr 做语法解析与文档校验，标注无法确认的部分，并保留“不用 X”等约束、对模糊请求追问。提供 Ctrl+G 集成、脚本模式与局域网共享服务模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微调 1.5B 模型本地 CPU 推理，安装后无需网络与 API key
- 命令对照 man pages 与 tldr 自校验，标注无法确认的部分
- Ctrl+G 将自然语言行直接替换为命令
- 模型权重、训练管线、数据与评测集全部公开

## 适用场景

- 忘记命令时用自然语言查询并得到可粘贴的 shell 命令
- 无网络环境下的命令辅助与解释
- 离线生成带约束条件的命令（如“不用 lsof”）
- 在树莓派或低配机器上运行命令助手

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6:  A Linux command assistant that runs on your own machine:
> L30: - 🔒 **Private and offline.** Everything runs locally on your CPU. Nothing you ask leaves your machine.
> L128: Qwen2.5-Coder-1.5B fine-tuned on tldr-pages, NL2Bash and questions and answers written by

## 星数曲线

```mermaid
xychart-beta
    title "arxhr007/lxask 星数(近 15 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 0 --> 296
    line [3, 4, 8, 62, 109, 140, 179, 220, 229, 234, 242, 252, 262, 268, 270]
```

2026-10-31 3 → 2026-12-05 270（+267）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fde36f94e105` · [字段定义](../../DATASET.md)*
