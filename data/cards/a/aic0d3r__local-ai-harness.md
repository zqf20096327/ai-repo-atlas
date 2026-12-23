# aic0d3r/local-ai-harness

⭐ 52 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/aic0d3r/local-ai-harness) · [官网](https://aic0d3r.github.io/local-ai-harness/) · 个人维护

**为本地 GPU 安装调优的 LLM 引擎并自动配置编码 agent 的工具**

面向本地运行 LLM 的命令行工具集：检测硬件后安装/切换多个本地推理引擎（含自有引擎与 Ollama、LM Studio、vLLM、llama.cpp 等已有服务器），并在每次切换时按引擎与模型重新调整编码 agent 的上下文、采样、压缩等参数。提供并行子 agent 流、引擎升级自测与回滚、token 削减栈、taint-gate 风险操作审批，以及将本地引擎桥接给 Claude Code、Codex CLI、OpenCode、Aider 等客户端的 serve 桥。Linux 为主，Windows beta、macOS 实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测硬件并自动安装、启动、切换 12 种本地引擎，按引擎/模型重新调优 agent 参数
- 并行 pi 子 agent 流，支持多路任务的 GPU 扩展与并行执行
- 引擎升级自测、失败自动回滚、减速超过 5% 时标记
- serve 桥将本地引擎以 Anthropic Messages/OpenAI 兼容接口提供给多个编码 agent 客户端

## 适用场景

- 在 Strix Halo/NVIDIA/AMD 本地硬件上为编码 agent 搭建调优好的本地 LLM 后端
- 一条命令切换本地引擎或模型而无需手动改 agent 配置
- 把 Claude Code、Codex CLI 等编码 agent 接到本地模型上运行
- 并行运行多个 agent 任务以利用 GPU 剩余算力

## 场景标签

`模型网关` `编码 Agent` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L75: Run `./harness use <engine>` or `./harness config` to swap among twelve local engines (CIRU, halogen, osmos, Strata
> L83: Use pi directly, drive Claude Code, Codex CLI, OpenCode, or Aider over `./harness serve`, or connect from desktop a

## 星数曲线

```mermaid
xychart-beta
    title "aic0d3r/local-ai-harness 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 37 --> 53
    line [38, 39, 40, 43, 44, 46, 48, 49, 50, 51, 52]
```

2026-11-24 38 → 2026-12-23 52（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `54ca8ee43a99` · [字段定义](../../DATASET.md)*
