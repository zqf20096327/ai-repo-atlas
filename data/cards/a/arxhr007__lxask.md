# arxhr007/lxask

⭐ 307 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/arxhr007/lxask) · [官网](https://arxhr007.github.io/lxask/) · 个人维护

**本地离线 Linux 命令助手：1.5B 模型生成并校验命令**

以 Rust 和 llama.cpp 构建的离线 Linux 命令助手：基于 Qwen2.5-Coder-1.5B 经 LoRA 与强化学习微调，从自然语言生成命令，并将命令对照 man 手册与 tldr 校验、解析 shell 语法。全程本地 CPU 运行，约占 1 GB 磁盘、峰值 1.3 GB 内存，无 GPU、无网络、无 API key。可选安全版 lxask sec 附带 177 个 Kali 工具文档目录，只解释、不安装不运行工具。每日一次后台检查新版本标签，可通过设置关闭。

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

- 本地 CPU 运行：约 1 GB 磁盘、峰值约 1.3 GB 内存，无需 GPU
- 生成命令对照 man 手册与 tldr 校验并标记无法确认的部分
- Ctrl+G 在 shell 提示符处直接将请求转为命令
- 可选 lxask sec 离线安全版，覆盖 177 个工具的文档目录

## 适用场景

- 忘记命令时用自然语言询问并得到可粘贴的命令
- 无网络或需数据不出本机的环境下生成 Linux 命令
- 渗透测试中离线查询安全工具的用法与标志参数
- 解释已有命令各部分的含义（--explain，不加载模型）

## 场景标签

`网络安全` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6:  A Linux command assistant that runs on your own machine:
> L19:  Qwen2.5-Coder-1.5B
> L34: - ✅ **Checks its own work.** Commands are checked against the man pages and tldr and parsed for shell syntax, then 

## 星数曲线

```mermaid
xychart-beta
    title "arxhr007/lxask 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 0 --> 328
    line [4, 8, 62, 109, 140, 179, 220, 229, 234, 242, 252, 262, 268, 270, 272, 274, 277, 287, 290, 296, 299]
```

2026-11-15 4 → 2026-12-14 299（+295）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9154cacf0f4f` · [字段定义](../../DATASET.md)*
