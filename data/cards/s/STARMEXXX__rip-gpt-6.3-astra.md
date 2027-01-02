# STARMEXXX/rip-gpt-6.3-astra

⭐ 121 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/STARMEXXX/rip-gpt-6.3-astra) · [官网](https://x.com/starmexxx) · 个人维护

**一条命令为你的电脑选装本地免费大模型，替代付费 Astra**

面向不想为云端订阅付费的个人用户的本地 LLM 一键配置工具：先检测本机 GPU/内存/磁盘，按两个公开排行榜的无审查分与智能分挑出能跑的最优模型与量化等级，再通过 Ollama 从 Hugging Face 拉取 GGUF 并调大默认 4K 上下文（最高 64K）。提供终端聊天、费用对比账单、Telegram 机器人（仅 localhost）、X 推文风格克隆，以及让 Claude Code/codex 等编码 agent 跑在本地模型上。Windows/macOS/Linux 提供安装脚本，全部离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测硬件并按 VRAM/内存预算挑选模型与量化等级
- 每个模型给出无审查分与智能分双评分，210 个模型每周刷新排行
- 修正 Ollama 默认 4K 上下文，按剩余内存烘焙至最高 64K
- Telegram 机器人无服务器无开端口，模型不离开本机

## 适用场景

- 一条命令在本机装上离线免费模型并开聊
- 让我的编码 agent（Claude Code/codex）跑在本地模型上免 token 费用
- 把 Telegram 当作随身入口连回家里电脑上的模型
- 用我自己的推文存档让模型模仿我的写作口吻

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L31: this thing looks at your computer, grabs the strongest free model it can actually run, and sets it all up in one co
> L50: ollama is the engine and it's great. the hard part is knowing which of hundreds of models actually fits your gpu, w
> L93: 1. **detect.** it reads your gpu, ram and free disk, and keeps some memory back for the screen and your open apps.

## 星数曲线

```mermaid
xychart-beta
    title "STARMEXXX/rip-gpt-6.3-astra 星数(近 16 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 131
    line [15, 23, 24, 27, 43, 88, 101, 106, 112, 114, 115, 117, 119, 120, 121, 121]
```

2026-12-14 15 → 2027-01-02 121（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `5457c8612cab` · [字段定义](../../DATASET.md)*
