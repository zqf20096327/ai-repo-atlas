# LocalMaxxer/LocalMaxxer

⭐ 1,282 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/LocalMaxxer/LocalMaxxer) · [官网](https://LocalMaxxer.org) · 组织维护

**在 8GB GPU 上离线快速运行大 MoE 模型的本地引擎**

用 Rust + Vulkan 从零编写的本地 LLM 运行引擎，面向 Windows、macOS（Apple Silicon）与 Linux。核心机制是 MoE 专家分布：把每层最常用的专家留在 GPU，其余在 CPU 与 RAM 上并行运行，配合投机解码（drafter 猜 8 个 token、大模型一次校验）与 Turbo 模式（GPU 保留热点部分、其余从 SSD 流式读取），使 700B+ 参数模型可在 16GB RAM + 8GB 显存上运行。提供安装包与终端一键安装，含 Skills 系统、PC 操作代理（文本/语音）、代码生成视频（MP4 输出）等功能。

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

- Rust + Vulkan 引擎，无 CUDA/ROCm/Python，支持 NVIDIA 与 AMD 显卡
- MoE 专家分配：GPU 保留高频专家，CPU 同步运行其余专家
- Turbo 模式在 16GB RAM + 8GB 显存运行 700B+ 参数的 DeepSeek V4.1 Flash
- Skills 系统（.md 导入，兼容 OpenClaw/Anthropic SKILL.md）与 PC Maxxer 操作代理

## 适用场景

- 在 8GB 显卡的游戏 PC 上离线运行大参数 MoE 模型
- 无网络/隐私要求场景下本地使用 LLM 对话与代码生成
- 通过语音或文本让 AI 操作 PC 完成任务
- 用代码生成方式制作带配音音乐的 MP4 短视频

## 场景标签

`推理引擎` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10:  Engine: Rust
> L212: Qwen 4 has 35 billion parameters, but each token only needs about 3 billion of them. LocalMaxxer keeps the parts y
> L222: ## How Is LocalMaxxer Different From Ollama Or LM Studio?

## 星数曲线

```mermaid
xychart-beta
    title "LocalMaxxer/LocalMaxxer 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1409
    line [4, 5, 6, 12, 16, 134, 216, 279, 419, 1008, 1282]
```

2026-12-18 4 → 2026-12-31 1,282（+1,278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `90a1c2f08662` · [字段定义](../../DATASET.md)*
