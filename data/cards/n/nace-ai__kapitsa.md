# nace-ai/kapitsa

⭐ 1,098 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/nace-ai/kapitsa) · [官网](https://kapitsa.vercel.app) · 组织维护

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 918 --> 1114
    line [934, 939, 954, 965, 984, 995, 1011, 1017, 1019, 1021, 1028, 1036, 1039, 1046, 1047, 1051, 1053, 1054, 1060, 1062, 1069, 1072, 1075, 1081, 1096, 1098, 1098]
```

2026-12-03 934 → 2027-01-02 1,098（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `95e8395e0e60` · [字段定义](../../DATASET.md)*
