# nace-ai/kapitsa

⭐ 995 · C++ · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/nace-ai/kapitsa) · [官网](https://kapitsa.vercel.app) · 组织维护

**面向编码 agent 的 Apple Silicon 本地 LLM 推理引擎**

在 Mac（M1 及以上，macOS 14+）上本地运行 Qwen、Nemotron、Flint 等模型的推理引擎，为编码 agent 提供服务。核心机制是以 KFlash 树形校验投机解码加速生成，prefill 部分工作交给 Neural Engine，支持跨多台 Mac 分担模型内存；启动 opencode、Claude Code、Codex、aider、Goose 等客户端，并在 127.0.0.1:8000 提供 OpenAI 与 Anthropic 兼容 API 及聊天页。仅支持 Apple silicon，不支持 Linux/Windows；附 C ABI SDK 与 Node.js 绑定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KFlash 投机解码：best-first 树校验，不改变输出 token
- 提供 OpenAI 与 Anthropic 兼容 API，可启动 8 种编码 agent
- 支持多台 Mac 协同承载放不进单机内存的模型
- kapitsa bench 提交/比较基准并接入社区排行榜

## 适用场景

- 在没有网络的 Mac 上用本地模型跑 Claude Code/Codex 等编码 agent
- 在 16-128 GB 不同内存的 Mac 上按表选择可运行的模型精度
- 通过 OpenAI 兼容端点把本地模型接入现有工具链

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Kapitsa is an inference engine for Apple silicon that runs Qwen, Nemotron and Recursive's Flint models locally, buil
> L46: - 🔌 **OpenAI and Anthropic APIs**: plus a chat page, on `127.0.0.1:8000`
> L151: Kapitsa decodes with **KFlash**. A draft model such as DFlash2 guesses the next seven tokens, with a few candidate

## 星数曲线

```mermaid
xychart-beta
    title "nace-ai/kapitsa 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 680 --> 1011
    line [707, 729, 738, 764, 787, 795, 799, 813, 819, 823, 829, 834, 845, 860, 872, 891, 893, 901, 880, 881, 912, 934, 939, 954, 965, 984, 984]
```

2026-11-08 707 → 2026-12-08 984（+277）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `95e8395e0e60` · [字段定义](../../DATASET.md)*
