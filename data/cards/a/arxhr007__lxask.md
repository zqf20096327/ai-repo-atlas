# arxhr007/lxask

⭐ 399 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/arxhr007/lxask) · [官网](https://arxhr007.github.io/lxask/) · 个人维护

**给 Linux 用户的离线命令行助手：本地 1.5B 模型生成并核验 shell 命令**

在本地 CPU 上运行的 Linux 命令助手：基于 Qwen2.5-Coder-1.5B 经 LoRA 微调与强化学习，输入自然语言生成 shell 命令；每条命令对照 man pages 与 tldr 解析检查，无法确认的部分予以标注，且不代为执行。占用约 1.1 GB 磁盘、峰值约 1.3 GB 内存，安装后无需网络。通过 install.sh 脚本安装，支持 x86_64/arm64、Nix 运行与手动放置文件；另有可选的 177 个安全工具文档包 lxask sec。Ctrl+G 可在提示符内直接转换。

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

- 生成命令后对照 man pages 与 tldr 检查并标注无法确认处
- 纯本地 CPU 运行，无网络、无 API key、无账户，不代为执行命令
- 可选 lxask sec 离线安全工具目录（177 个 Kali/Parrot 工具文档）
- Ctrl+G 在 shell 提示符内将自然语言转为命令；支持 --refine 修订与 --explain 解释

## 适用场景

- 忘记 Linux 命令时用自然语言直接提问获取命令
- 离线/受限网络环境下生成 shell 命令
- 渗透测试场景下查询安全工具的用法与可用性
- 解释与核验已有命令的含义

## 场景标签

`网络安全` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L28: $ lxask "show disk usage of each folder here, biggest first"
> L34: - ✅ **Checks its own work.** Commands are checked against the man pages and tldr and parsed for shell syntax, then 
> L170: Qwen2.5-Coder-1.5B fine-tuned on tldr-pages, NL2Bash and questions and answers written by

## 星数曲线

```mermaid
xychart-beta
    title "arxhr007/lxask 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 212 --> 416
    line [229, 234, 242, 252, 262, 268, 270, 272, 274, 277, 287, 290, 296, 299, 307, 318, 329, 346, 353, 375, 389, 397, 398, 399]
```

2026-11-27 229 → 2026-12-26 399（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9ad48f04efeb` · [字段定义](../../DATASET.md)*
