# Agentic-System-Lab/agent-loop-visualizer

⭐ 60 · Python · Apache-2.0 · 推送 2026-11-07 · [GitHub](https://github.com/Agentic-System-Lab/agent-loop-visualizer) · [官网](https://agentic-system-lab.github.io/agent-loop-visualizer/) · 组织维护 · 中文 README

**可视化学习工具：逐 token 展示 agent 循环的运行过程**

为学习 agent 底层机制而做的交互式可视化页面：聊天框背后模型提出动作、harness 执行动作的循环被逐步绘制，包括每个特殊 token 的候选与概率。模型可选 Gemma 4 E2B 或 Qwen3.5-0.8B，经 transformers 本地运行或 vLLM（Docker 或自建服务器）；harness 可用自带的，或交给 pi 并可由 Claude/GPT 驱动。附 12 个可动手的实验、英文与繁体中文双语界面，与 Agent Atlas 课程 Unit 01 读本各节对应。要求 macOS/Linux 或 CUDA 环境，经 just 命令安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐步绘制 agent 循环与每个 token 的 top 5 候选及概率
- 支持 transformers 本地与 vLLM 两种模型运行方式，harness 可换成 pi
- MTP 投机解码开关与 Docker 沙箱内 run_python 画图
- 英文与繁体中文双语，与课程读本章节一一对应

## 适用场景

- 学习 agent 循环中模型提议动作、harness 执行的机制
- 对比不同模型的工具调用文本格式差异
- 观察 MTP 投机解码在不同任务上的猜测表现
- 配合 Agent Atlas 课程做动手实验

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: This project is for learning: it shows how an agent loop works underneath, in a way more intuitive and visual than r
> L14: - **How it works**: maps each step of one turn to the code that does it, each excerpt a click away from its lines o

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/agent-loop-visualizer 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 29 --> 62
    line [31, 32, 37, 46, 50, 52, 54, 56, 57, 58, 59, 60, 60]
```

2026-10-29 31 → 2026-12-02 60（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `19b2c891b732` · [字段定义](../../DATASET.md)*
