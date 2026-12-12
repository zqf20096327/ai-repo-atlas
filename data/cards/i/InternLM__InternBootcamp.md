# InternLM/InternBootcamp

⭐ 353 · Python · 推送 2026-12-07 · [GitHub](https://github.com/InternLM/InternBootcamp) · 组织维护 · 中文 README

**面向研究者的 LLM 智能体可验证任务训练与评测环境框架**

InternAgentHarness（InternBootcamp）将智能体任务统一封装为可执行、可交互、可验证的环境实例，每类任务由任务提示生成、工具执行、交互控制、奖励计算四部分组成，覆盖工具调用、路径规划、金融推理、游戏决策等场景。通过 verl 的 multi-round toolcall 流程与 SGLANG rollout 的状态控制实现多轮工具调用与强化学习训练，并提供 BootCampCLI 支持本地调试后扩展到批量轨迹采集、SFT 数据过滤、RL rollout 与评测。安装方式为 git clone 后 pip install。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一封装任务为提示生成/工具执行/交互控制/奖励计算四组件
- 绑定 verl multi-round toolcall 与 SGLANG rollout 状态控制实现 agentic RL
- BootCampCLI 支持单任务调试到批量轨迹采集、RL rollout、评测的闭环
- 分布式 Master-Worker 工具服务器支持多机部署、负载均衡与 Web 监控

## 适用场景

- 构建可验证的智能体训练环境用于强化学习
- 批量采集多轮工具调用轨迹并做失败样例分析
- 评测模型的工具使用与长程决策能力
- 扩展自定义任务接入统一训练评测流程

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L15: **InternAgentHarness** (InternBootcamp) 是一个面向大语言模型智能体训练与评测的可扩展合成环境框架。
> L80: InternAgentHarness 深入绑定了verl的multi-round toolcall的流程，通过SGLANG-rollout的state control，实现对专业场景的toolcall调用、reward计算、模型训

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/InternBootcamp 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-12-12"]
    y-axis "stars" 351 --> 354
    line [352, 353, 353]
```

2026-11-13 352 → 2026-12-12 353（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b32bd2248ae2` · [字段定义](../../DATASET.md)*
