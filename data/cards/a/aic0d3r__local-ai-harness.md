# aic0d3r/local-ai-harness

⭐ 52 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/aic0d3r/local-ai-harness) · [官网](https://aic0d3r.github.io/local-ai-harness/) · 个人维护

**为 GPU 安装并调优本地 LLM 引擎、对接编码 agent 的本地 AI 工具集**

面向本地运行 LLM 的开发者：自动探测硬件并安装调优引擎，按引擎/模型自动调整编码 agent 的上下文、输出上限与采样参数；支持十二条本地引擎与既有 Ollama/LM Studio/vLLM/llama.cpp 服务器，可一命令切换并自动回滚失败升级。提供并行 pi 子代理流、token 削减与语义搜索栈、taint-gate 沙箱安全层，并通过本地桥接服务 Claude Code、Codex CLI、OpenCode、Aider 等客户端。Linux 完整支持，Windows 为 beta，macOS 仅连接模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 探测硬件与实时速度后按引擎/模型自动重调 agent 配置
- 支持并行 pi 子代理流并实测多流加速数据
- 引擎升级自测、失败自动回滚、标记减速
- taint-gate 沙箱执行外部内容触发的风险命令

## 适用场景

- 在 Strix Halo/RTX/Apple 等硬件上搭建本地编码 agent 环境
- 在多条本地推理引擎之间一键切换而无需手动重配 agent
- 通过本地桥接让 Claude Code/Codex CLI 使用本地模型
- 并行运行多个子代理加速代码库审查与批量编辑

## 场景标签

`模型网关` `编码 Agent` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L7: It supports Linux Strix Halo, NVIDIA, AMD, Intel, and Apple hardware, plus a local bridge for Claude Code, Codex CLI
> L39: Setup probes your hardware and live prefill/decode speeds, then configures pi for the exact backend running on your
> L75: Run `./harness use <engine>` or `./harness config` to swap among twelve local engines (CIRU, halogen, osmos, Strata

## 星数曲线

```mermaid
xychart-beta
    title "aic0d3r/local-ai-harness 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 39 --> 53
    line [40, 43, 44, 46, 48, 49, 50, 51, 52, 51, 52, 52]
```

2026-12-03 40 → 2027-01-02 52（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0aba4d4825a7` · [字段定义](../../DATASET.md)*
