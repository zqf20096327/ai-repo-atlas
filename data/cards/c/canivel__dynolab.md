# canivel/dynolab

⭐ 456 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/canivel/dynolab) · [官网](https://dynolab.dev) · 组织维护

**面向 Apple Silicon 的 AI 安全与可解释性研究工作台**

开源 Mac 应用，用于在本地运行 AI 模型并研究其行为：在同一可视化工作区内提问、检视请求、捕获内部激活并测试假设，支持实验保存与对比。核心功能覆盖激活浏览、干预（缩放/消融/修补/引导）、线性探针训练、SAE 沙盒、神经元图谱与 token 分析；模型以 MLX 或 GGUF（llama.cpp）本地推理，可经 SSH 隧道组建 Mac+NVIDIA GPU 池。另提供 Python SDK、HTTP API、OpenAI 兼容 Router 与 MCP 桥。需 Apple Silicon 与 macOS 14+，仅下载 DMG 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 激活捕获、干预、探针、SAE 与神经元图谱等可解释性研究工具
- 本地推理支持 MLX 与 GGUF（llama.cpp），实验性 Mac+NVIDIA GPU 池
- 应用内 Assistant 通过本地模型规划实验并在执行前请求批准
- 提供 Python SDK、HTTP API、OpenAI 兼容 Router 与本地 MCP 接口

## 适用场景

- 在本地研究模型内部激活与神经元行为
- 训练线性探针或小型 SAE 并查看留出指标
- 让 Claude Code/Codex 运行在自己下载的本地模型上
- 记录可复现的实验 notebook 并导出带出处的测量结果

## 场景标签

`推理引擎` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L21: **Dyno Lab is a free, open-source Mac app for running AI models and investigating how they behave.** Ask a question
> L104: These are experimental research tools. Activation norms, token probabilities and model-emitted thinking are observ

## 星数曲线

```mermaid
xychart-beta
    title "canivel/dynolab 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 398 --> 462
    line [407, 404, 403, 456, 453, 452, 444, 452, 453, 415, 413, 411, 409, 416, 456, 457, 456, 456]
```

2026-12-03 407 → 2027-01-01 456（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `98082ea3a286` · [字段定义](../../DATASET.md)*
