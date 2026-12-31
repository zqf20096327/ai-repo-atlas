# 0xCodez/all-uncensored-ai

⭐ 34 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/0xCodez/all-uncensored-ai) · [官网](https://beyond-media.ai/) · 个人维护

**一条命令为本机硬件挑选、安装并调优本地无审查 LLM**

uai 是一个命令行工具：读取设备的 GPU、RAM、显存与磁盘空间，从模型目录中按 UGI/NatInt 分数挑选适配的无审查及原始版本模型，安装 Ollama 并创建按可用内存定制上下文（8K–64K）的 my-ai，随后测速；`uai test` 用 20 个常被拒绝的问题做粗检。支持 Windows/macOS/Linux 一行安装，手机端提供 PHONE.md 的文件与 4 步指引。局限：Mac、Linux 与手机的测速尚未实测；Ollama 无法下载分片模型，此类需改用 llama.cpp。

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

- 按硬件预算（显存/RAM 比例扣除）自动挑选适配模型与最佳量化
- 构建按空闲内存定制的 8K–64K 上下文，规避 Ollama 默认 4K 限制
- uai test：20 个常被拒绝问题与 tokens/s 测速
- 手机端按 RAM 给出确切模型文件与 PocketPal AI 的 4 步运行指引

## 适用场景

- 在本地电脑上一条命令装好适合自己的无审查模型并离线使用
- 长对话场景需要超过 4K 的上下文配置
- 对比无审查版与厂商原始版模型在同一问题上的回答
- 通过 PocketPal AI 在手机上运行本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Cloud AIs refuse or hedge on plenty of harmless questions, and every chat goes to their servers. Choosing a local u
> L14: - It reads your GPU, RAM and free disk, then picks the strongest uncensored model that fits, or tells you if the on
> L69: 3. It installs Ollama and the model, tunes it, tests the speed, and you chat in the terminal (`ollama run my-ai`) o

## 星数曲线

```mermaid
xychart-beta
    title "0xCodez/all-uncensored-ai 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 8 --> 36
    line [10, 26, 27, 28, 29, 30, 31, 32, 34, 34]
```

2026-12-13 10 → 2026-12-31 34（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `891fee1672c2` · [字段定义](../../DATASET.md)*
