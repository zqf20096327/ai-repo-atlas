# arxhr007/lxask

⭐ 270 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/arxhr007/lxask) · [官网](https://arxhr007.github.io/lxask/) · 个人维护

**离线 Linux 命令助手：本地 1.5B 模型生成命令并对照文档核查**

在本地 CPU 运行的 Linux 命令助手，基于 Qwen2.5-Coder-1.5B（LoRA 微调与强化学习），用 Rust 与 llama.cpp 构建，约 1.1 GB 磁盘、1.3 GB 峰值内存，安装后无需网络、账户或 API key。生成的命令会对照 man pages 与 tldr 核查、解析 shell 语法，并对无法确认的部分给出标记；README 同时声明它不执行命令、不保证命令可用。提供 install.sh 脚本安装、Nix 运行、手动部署与 Hugging Face 权重下载。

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

- 本地 CPU 推理，约 1.3 GB 峰值内存，无需 GPU
- 命令对照 man pages 与 tldr 核查并标记无法确认的部分
- 可选离线安全版本 lxask sec，含 177 个 Kali/Parrot 工具文档目录
- 通过 Ctrl+G 集成到 shell，支持 --explain、--refine、局域网 serve 模式

## 适用场景

- 忘记命令时用自然语言询问并直接得到命令
- 生成命令前核查其语法与文档依据
- 离线/内网环境下辅助日常 Linux 操作
- 渗透测试工作流中查询安全工具用法

## 场景标签

`网络安全` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  A Linux command assistant that runs on your own machine:
> L34: - ✅ **Checks its own work.** Commands are checked against the man pages and tldr and parsed for shell syntax, then 
> L162: Qwen2.5-Coder-1.5B fine-tuned on tldr-pages, NL2Bash and questions and answers written by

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `acd600a95345` · [字段定义](../../DATASET.md)*
