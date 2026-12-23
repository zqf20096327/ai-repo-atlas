# arxhr007/lxask

⭐ 389 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/arxhr007/lxask) · [官网](https://arxhr007.github.io/lxask/) · 个人维护

**离线 Linux 命令助手：本地 1.5B 模型按 man/tldr 校验生成命令**

以 Rust + llama.cpp 运行 Qwen2.5-Coder-1.5B（经 LoRA 与强化学习微调）的本地 Linux 命令助手：输入自然语言生成命令，对照 man pages 与 tldr 校验并解析 shell 语法，标记无法确认的部分；支持 Ctrl+G 在提示符处替换输入、--explain 逐段解释已有命令、--refine 修改请求、局域网服务器模式。安装约 1.1 GB 磁盘、峰值约 1.3 GB 内存，无需 GPU 与网络；可选安全版 lxask sec 附 177 个工具文档目录。每日后台查询一次 GitHub 更新标签（可关闭），其余全部离线。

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

- 本地 CPU 运行，约 1 GB 磁盘 / 1.3 GB 内存，无需 GPU、API key 或网络
- 生成的命令对照 man pages 与 tldr 校验并标记无法确认的部分
- NL2SH-ALFA 基准求解 62%（微调前基线 54%），公开全部测量与失败样本
- 可选 lxask sec 提供 177 个 Kali/Parrot 工具的离线文档目录，检测 PATH 中已装工具

## 适用场景

- 忘记命令语法时用自然语言询问并得到可校验的命令
- 无网络或强调隐私的环境下生成与解释 Linux 命令
- 渗透测试场景查询本地已装安全工具的用法
- 保持 'without X' 类限制条件并让助手确认模糊请求

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6:  A Linux command assistant that runs on your own machine:
> L7:  no Ollama, no Docker, no root, no API key, no cloud, no account.
> L34: - ✅ **Checks its own work.** Commands are checked against the man pages and tldr and parsed for shell syntax, then 

## 星数曲线

```mermaid
xychart-beta
    title "arxhr007/lxask 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 116 --> 413
    line [140, 179, 220, 229, 234, 242, 252, 262, 268, 270, 272, 274, 277, 287, 290, 296, 299, 307, 318, 329, 346, 353, 375, 389]
```

2026-11-24 140 → 2026-12-23 389（+249）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6fdcba9bc440` · [字段定义](../../DATASET.md)*
