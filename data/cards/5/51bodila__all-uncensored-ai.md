# 51bodila/all-uncensored-ai

⭐ 7,899 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/51bodila/all-uncensored-ai) · [官网](https://0xcodila.com/uncensored-ai/) · 个人维护

**一条命令为本地设备挑选并配置 Ollama 无审查模型**

一个 Python CLI 工具（uai）：读取设备的 GPU、VRAM、内存与磁盘空间，从排行榜（UGI/NatInt 分数）中挑选适配的无审查或原版模型，安装 Ollama 与模型并生成按可用内存调整上下文长度（8K–64K）的 my-ai 实例。附带模型对比、拒绝率测试（20 题）、硬件适配检查、手机端模型选择指引（PocketPal AI）及与编程 agent 的桥接命令。安装后可离线使用；Windows/macOS/Linux/手机均支持，手机与 Mac/Linux 平台尚无实测数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取硬件后自动挑选并安装适配的模型，按内存调整上下文 8K–64K
- uai test 用 20 个常见拒绝问题测试模型，uai compare 并排对比两个模型
- 从 GGUF 头读取聊天内存需求，按 Q4_K_M→Q2_K 顺序尝试量化
- 提供 --profile 模拟硬件、--json 机器可读输出等脚本化能力

## 适用场景

- 在自己的电脑上离线运行不拒答的本地模型
- 不确定自己的显卡/内存能跑哪个模型时自动挑选
- 对比无审查版与原版模型在同一硬件上的表现
- 在手机上按 RAM 找到可运行模型文件与安装步骤

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Cloud AIs refuse or hedge on plenty of harmless questions, and every chat goes to their servers. Choosing a local u
> L68: 3. It installs Ollama and the model, tunes it, tests the speed, and you chat in the terminal (`ollama run my-ai`) o

## 星数曲线

```mermaid
xychart-beta
    title "51bodila/all-uncensored-ai 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1931 --> 8441
    line [2473, 5288, 5912, 6354, 6839, 7045, 7357, 7899]
```

2026-12-12 2,473 → 2026-12-19 7,899（+5,426）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d7815098d994` · [字段定义](../../DATASET.md)*
