# itayinbarr/little-coder

⭐ 2,782 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/itayinbarr/little-coder) · [官网](https://itayinbarr.github.io/little-coder/) · 个人维护

**面向小参数本地模型的终端编码 agent（基于 pi）**

基于 pi 构建的终端编码 agent，针对小型本地模型调优：pi 提供 agent 循环、多 provider API、TUI 与会话树，little-coder 在其上叠加约 30 个扩展、30 个技能文件与 Python 基准 harness，冷启动上下文约 7k token。提供 Plan Mode（sub-coder 调研+澄清提问+计划落盘）、Deep Research、子会话派发、后台任务、分阶段模型切换与缓存命中率状态栏。默认对接本地 llama.cpp 上的 Qwen4-35B-A3B，也支持 Ollama、LM Studio 与 Anthropic/OpenAI 云模型。需 Node.js 22.19+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认模型为本地 llama.cpp 上的 Qwen4-35B-A3B，启动时自动探测服务端上下文窗口
- Plan Mode 与 /implement 分离调研与执行，计划以独立会话实施
- 子会话 sub-coder 默认只读派发，支持后台任务与按阶段切换模型
- 状态栏显示缓存命中率、上下文用量与自动压缩状态

## 适用场景

- 在笔记本上用本地小模型对项目代码进行读写编辑
- 让 agent 先生成计划再切模型实施，节省上下文
- 用后台任务跑训练/构建并在事件触发时唤醒模型
- 对比不同 provider（本地/云端）模型的编码表现

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: **A coding agent tuned for small local models, built on top of pi.**
> L13: little-coder is **pi + 30-odd extensions + 30 skill markdown files + a Python benchmark harness**. It doesn't fork 
> L53: This is the canonical setup little-coder is tuned for: a local llama.cpp server hosting Qwen4-35B-A3B (Qwen3.6-35B-

## 星数曲线

```mermaid
xychart-beta
    title "itayinbarr/little-coder 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2738 --> 2786
    line [2742, 2743, 2744, 2745, 2747, 2748, 2750, 2751, 2753, 2757, 2761, 2762, 2765, 2766, 2768, 2771, 2772, 2775, 2778, 2780, 2782]
```

2026-11-27 2,742 → 2026-12-26 2,782（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e67f7a0547b9` · [字段定义](../../DATASET.md)*
