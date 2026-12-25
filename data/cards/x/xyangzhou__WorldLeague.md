# xyangzhou/WorldLeague

⭐ 27 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/xyangzhou/WorldLeague) · [官网](https://xyangzhou.github.io/WorldLeague/) · 组织维护

**面向研究者的具身智能物理能力评测基准（60 个仿真机器人任务）**

WorldLeague 是一个具身 AI 基准，在 60 个交互式家庭场景任务上对比 VLM、VLA 与 WAM 三类系统。任务分 WorldSeek/WorldShape/WorldShift 三个赛道，覆盖导航、接地、几何、物理、记忆、控制六个维度；评分采用反映部分进度的 Interactive Score 与完整目标成功率两项指标。VLM 通过 WorldHarness 接口发出指令并读取反馈，连续控制任务覆盖 59 个。运行依赖 OmniGibson 3.7.1 + Isaac Sim 4.5.0 及需授权的 BEHAVIOR-1K 资产，GPU 评测需 NVIDIA RTX GPU。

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

- 60 个家庭任务，三赛道六维度组织，73 个终端问题
- VLM 经 WorldHarness 观察相机视图与执行反馈逐轮决策
- Interactive Score 记录部分进度，物理成功率单独统计
- 任务生成器从 24 个模板在 CPU 上采样训练任务池

## 适用场景

- 在同一仿真环境下横向对比不同具身 AI 系统的任务完成度
- 生成带种子可复现的训练任务池用于策略训练
- 将自有策略通过 WebSocket 或 Chat Completions 接口接入评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L23:  WorldLeague evaluates what an embodied agent can accomplish in 60 interactive household tasks.
> L58: Which physical goals can today’s AI systems achieve on their own? WorldLeague compares VLMs, VLAs and WAMs on 60 si
> L60: Among the 13 systems evaluated in the paper, Claude Fable 5.2 completed 13 of 60 goals and earned the highest mean 

## 星数曲线

```mermaid
xychart-beta
    title "xyangzhou/WorldLeague 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-25"]
    y-axis "stars" 18 --> 28
    line [19, 21, 22, 26, 27, 27]
```

2026-11-26 19 → 2026-12-25 27（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1fa0418ac5fe` · [字段定义](../../DATASET.md)*
