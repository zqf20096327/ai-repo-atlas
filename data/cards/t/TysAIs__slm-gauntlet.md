# TysAIs/slm-gauntlet

⭐ 13 · HTML · MIT · 推送 2026-11-17 · [GitHub](https://github.com/TysAIs/slm-gauntlet) · 个人维护

**面向 sub-12B 小模型的代理能力基准测试：320 项任务确定性打分**

针对 12B 以下小语言模型的基准测试工具：320 项任务、14 个套件，测量模型作为子代理的能力，包括工具调用、错误恢复、指令遵循、长上下文检索、结构化输出、编码与吞吐量。任务通过模型的 OpenAI 兼容端点在多轮代理循环中运行，工具在内存沙箱中真实执行；评分全部为确定性机制，不使用 LLM 评审。排行榜由脚本从随语料发布的运行日志重算校验，标注测量所用硬件与量化配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 320 项任务、14 个套件的基准，聚焦工具调用/检索/编码/指令遵循
- 评分完全确定性：文本断言、JSON schema 校验、正则等三层，无 LLM 评审
- 每个上榜配置的运行日志随语料发布，脚本可在克隆中重算并校验一致性
- 卡生成器自动检测本地 GPU 与显存，模型卡标注测量硬件

## 适用场景

- 在自有硬件上复测 sub-12B 模型的代理任务表现
- 为本地部署选型比较不同量化配置的小模型得分
- 检查基准得分是否与公开日志可复算一致

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: A benchmark for **small language models** (sub-12B class) that runs on whatever device you have — NVIDIA, AMD, or Ap
> L130: Every task is run against your model's OpenAI-compatible endpoint (`/v1/chat/completions`) through a **multi-turn 
> L138: Three layers, all deterministic:

## 星数曲线

```mermaid
xychart-beta
    title "TysAIs/slm-gauntlet 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-26 13 → 2026-12-28 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4563defee363` · [字段定义](../../DATASET.md)*
