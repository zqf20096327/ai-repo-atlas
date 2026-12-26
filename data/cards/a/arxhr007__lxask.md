# arxhr007/lxask

⭐ 403 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/arxhr007/lxask) · [官网](https://arxhr007.github.io/lxask/) · 个人维护

**离线 Linux 命令助手：本地 1.5B 模型生成并核对命令**

在本地 CPU 上运行的 Linux 命令助手，基于 Qwen2.5-Coder-1.5B（LoRA 与强化学习微调），Rust 与 llama.cpp 实现，安装后约 1.1 GB 磁盘、峰值 1.3 GB 内存，无需网络、API key 或 root。生成的每条命令对照 man pages 与 tldr 文档核对并解析 shell 语法，标注无法确认的部分；支持 Ctrl+G 直接将请求行替换为命令、--explain 解释已有命令、--refine 修订上一次请求。可选 lxask sec 版本附带 177 个 Kali/Parrot 时代安全工具的离线文档，检测本机已有工具但从不运行任何工具。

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

- 纯离线运行：CPU 推理，无需 GPU、网络、API key 或 root
- 生成命令对照 man pages 与 tldr 核对，标注无法确认之处
- 可选 lxask sec：177 个安全工具的离线文档与 PATH 检测
- 支持 Ctrl+G 集成 shell、--explain、--refine、局域网 serve 模式

## 适用场景

- 忘记命令时用自然语言问一句拿到可用命令
- 无网络环境（air-gapped）下的 Linux 命令查询
- 渗透测试场景查询安全工具用法与依赖包安装命令
- 写脚本时用 --command-only 只取命令文本

## 场景标签

`AI 助手` `网络安全` · 领域:对话与助手

## 证据(README 行号)

> L6:  A Linux command assistant that runs on your own machine:
> L19:  Qwen2.5-Coder-1.5B
> L34: - ✅ **Checks its own work.** Commands are checked against the man pages and tldr and parsed for shell syntax, then 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `aefa4dd7ddfd` · [字段定义](../../DATASET.md)*
