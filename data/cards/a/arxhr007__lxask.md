# arxhr007/lxask

⭐ 397 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/arxhr007/lxask) · [官网](https://arxhr007.github.io/lxask/) · 个人维护

**离线 Linux 命令助手：1.5B 本地模型按手册生成并校验命令**

在本地 CPU 运行的 Linux 命令生成工具：基于 Qwen2.5-Coder-1.5B 微调（LoRA + 沙盒强化学习），用 Rust 与 llama.cpp 加载 GGUF 权重，约 1.1 GB 磁盘、峰值 1.3 GB 内存、无需 GPU。生成命令后对照 man pages 与 tldr 校验并解析 shell 语法，无法确认的部分会标注；支持 Ctrl+G 将自然语言行替换为命令、--refine 修订、--explain 逐段解释已有命令。安装后离线运行，每天仅后台查询一次版本标签（可关闭）。另提供可选的 177 工具安全目录 lxask sec，只解释与检测工具可用性，不安装或执行工具。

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

- 本地 CPU 运行：约 1.1 GB 磁盘、峰值 1.3 GB 内存，无需 GPU 与网络
- 生成命令对照 man pages/tldr 校验并标注无法确认的部分
- 可选 lxask sec：177 个安全工具目录，检测 PATH 中工具可用性，不执行工具
- --serve 可在局域网提供共享服务，--explain 无模型即时解释命令

## 适用场景

- 忘记命令时用自然语言查询并直接 Ctrl+G 替换为命令
- 无网络或不愿使用云 API 的机器上生成 Linux 命令
- 渗透测试场景查询 Kali 工具用法与参数
- 脚本中用 --command-only 获取纯命令输出

## 场景标签

`网络安全` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6:  A Linux command assistant that runs on your own machine:
> L32: - 🔒 **Private and offline.** Everything runs locally on your CPU. Nothing you ask leaves your machine.
> L170: Qwen2.5-Coder-1.5B fine-tuned on tldr-pages, NL2Bash and questions and answers written by

## 星数曲线

```mermaid
xychart-beta
    title "arxhr007/lxask 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 158 --> 418
    line [179, 220, 229, 234, 242, 252, 262, 268, 270, 272, 274, 277, 287, 290, 296, 299, 307, 318, 329, 346, 353, 375, 389, 397]
```

2026-11-25 179 → 2026-12-24 397（+218）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `76a0b7f48a4d` · [字段定义](../../DATASET.md)*
