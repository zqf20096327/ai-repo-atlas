# JakeATX/llamAmpere

⭐ 468 · C++ · MIT · 推送 2026-11-29 · [GitHub](https://github.com/JakeATX/llamAmpere) · 个人维护

**面向 RTX 30 系 Ampere 显卡优化的 llama.cpp 分支**

基于主线 llama.cpp v1.0 的分支，针对 NVIDIA RTX 30 系 Ampere 卡做推理调优：内置按显存大小划分的预设（8/10/12/24 GB dense），支持 MTP 草稿头投机解码、KV 缓存量化、专家权重在卡与内存间拆分、RAM/磁盘提示缓存与预热。运行 Qwen3.8 系列模型，最长支持 262K 上下文；提供 Linux/Windows 预编译发布包。多用户并发暂不支持，Windows 构建未在 GPU 上实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按卡型显存的 --preset 预设（24dense/12dense/10dense/8dense）
- MTP 草稿头投机解码与 KV 缓存量化
- 8–24 GB 显卡支持 200K+ 长上下文配置
- Linux tar / Windows zip 预编译发布包

## 适用场景

- 在 RTX 3090/3080/3070 上本地运行 Qwen3.8 等大模型
- 消费级显卡上跑 10 万级 token 长上下文推理
- 8–12 GB 显存配置下加载 MoE 模型推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: llamAmpere is based on mainline llama.cpp (v1.0), tuned for NVIDIA RTX 30-series Ampere cards. With 1.0 we prioritiz
> L97: **Let your coding agent set it up:** paste this into Claude Code, Codex, Cursor or Copilot: *"Set up llamAmpere on 
> L111: ./llama-server --preset 24ink -m /path/to/Inkling-2-Mini-ATX-NVFP4Q8-5.4bpw.gguf -md /path/to/Inkling-2-Mini-ATX-D

## 星数曲线

```mermaid
xychart-beta
    title "JakeATX/llamAmpere 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 159 --> 496
    line [192, 200, 202, 205, 207, 187, 296, 311, 352, 376, 378, 380, 382, 385, 393, 399, 402, 405, 406, 412, 414, 435, 452, 462, 465, 468, 468]
```

2026-10-29 192 → 2026-12-01 468（+276）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `984e02c530ba` · [字段定义](../../DATASET.md)*
