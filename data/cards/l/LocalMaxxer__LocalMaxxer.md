# LocalMaxxer/LocalMaxxer

⭐ 1,682 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/LocalMaxxer/LocalMaxxer) · [官网](https://LocalMaxxer.org) · 个人维护

**本地 LLM 推理引擎：在 8 GB GPU 上离线运行大模型与 Agent**

基于 Rust 与 Vulkan 的本地大模型运行应用，支持 Windows、macOS（Apple Silicon）与 Linux，完全离线运行。核心机制包括 SSD 流式加载超出显存/内存的模型、Turbo 投机解码加速（Qwen 4 约 100 tok/s、DeepSeek V4.1 Flash 约 30 tok/s）以及针对特定模型手工调优的 Turbo 引擎和通用引擎双轨设计。内置 MaxxBot 定时任务机器人、PC Maxxer 桌面自动化、计划式工具执行与代码生成视频功能。提供安装包与终端脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust + Vulkan 引擎，模型可从 SSD 流式加载，无体积上限
- Turbo 投机解码：Qwen 4 在 8 GB GPU 上约 100 tok/s
- MaxxBot 机器人支持定时、循环协作与任意模型
- PC Maxxer 桌面操作（文本/语音）与代码生成视频

## 适用场景

- 在无网络环境下私下运行本地大模型对话
- 给机器人安排定时任务并接力完成
- 让模型直接操作我的电脑完成桌面任务
- 用一句话生成代码动画视频

## 场景标签

`GUI 自动化` `推理引擎` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L6:  Runs any open model, including models too large for GPU/RAM - by streaming from SSD.
> L161: ### Two Engines In One App
> L109: **MaxxBots are tiny bots that do real jobs on your computer.** Give one a job in plain words, pick the model that 

## 星数曲线

```mermaid
xychart-beta
    title "LocalMaxxer/LocalMaxxer 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1681
    line [4, 5, 6, 12, 16, 134, 216, 279, 419, 1008, 1282, 1529, 1529]
```

2026-12-18 4 → 2027-01-02 1,529（+1,525）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f6684c86c08a` · [字段定义](../../DATASET.md)*
