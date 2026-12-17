# 51bodila/all-uncensored-ai

⭐ 7,045 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/51bodila/all-uncensored-ai) · [官网](https://0xcodila.com/uncensored-ai/) · 个人维护

**为个人电脑/手机一键挑选并安装本地无审查模型的开源 CLI 工具**

uai 是一个安装调优工具：读取本机 GPU、内存与磁盘，从按无审查程度排序的模型目录中选出适配本机的模型，自动安装 Ollama 与模型并按空闲内存调整上下文长度（8K–64K），随后可在终端或 Ollama 应用中离线聊天。附带 20 题拒绝测试、双模型对比、手机端 PocketPal AI 指引与 GrokBot 桥接。安装需 Python 3.9+，支持 Windows/macOS/Linux 与脚本化 --json 输出；未覆盖的硬件组合速度未实测。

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

- 一条命令完成硬件检测、模型选择、Ollama 与模型安装及上下文调优
- 按 UGI/NatInt 分数对无审查版与原版模型并列排序
- uai test 以 20 个常见被拒问题检验模型回答情况
- 支持手机端：按 RAM 推荐模型文件与 PocketPal AI 运行步骤

## 适用场景

- 在本地离线运行自己的无审查聊天模型
- 根据显卡显存和内存挑选能跑得动的量化模型
- 把本地模型接入 GrokBot 或编码代理使用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Cloud AIs refuse or hedge on plenty of harmless questions, and every chat goes to their servers. Choosing a local u
> L14: - It installs Ollama and the model, then builds `my-ai` with a context sized to your free memory (8K to 64K).
> L68: 3. It installs Ollama and the model, tunes it, tests the speed, and you chat in the terminal (`ollama run my-ai`) o

## 星数曲线

```mermaid
xychart-beta
    title "51bodila/all-uncensored-ai 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2016 --> 7502
    line [2473, 5288, 5912, 6354, 6839, 7045]
```

2026-12-12 2,473 → 2026-12-17 7,045（+4,572）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2fe9febaf52d` · [字段定义](../../DATASET.md)*
