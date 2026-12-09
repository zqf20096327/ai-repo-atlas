# Innopolis-Robotics-Society/llm_swarm

⭐ 10 · Python · 推送 2026-11-17 · [GitHub](https://github.com/Innopolis-Robotics-Society/llm_swarm) · [官网](https://arxiv.org/abs/2611.12654) · 组织维护 · 中文 README

**科研团队的 LLM 驱动多机器人集群 ROS 2 协调仿真**

基于 ROS 2 Humble 的多机器人仿真项目：20 台差速驱动机器人在 2D Stage 环境中导航，使用 MAPF-LNS2 与 PBS 两种规划器生成无碰撞路径，Nav2 负责局部导航，BehaviorTree.CPP 编排运行模式。LLM 层提供三条通道（反应式、主动观察、操作员聊天），通过 Ollama 本地模型或 OpenAI 兼容端点（vLLM/Groq）产出任务规划与告警决策；决策数据以 JSONL 落盘供后续 SFT。提供 Docker 一键启动、RViz 操作面板与 lnav 日志查看脚本。附 arXiv 预印本与 ROS bag 数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 机器人集群仿真，MAPF-LNS2/PBS 双规划器与 leader-follower 编队
- LLM 三通道（反应式/主动观察/操作员聊天）接入 BT 编排
- 支持 Ollama 本地推理与 OpenAI 兼容端点，llm_endpoint 参数自动解析后端
- 决策数据落盘 JSONL 供 SFT，附带 lnav 日志过滤脚本与 RViz 操作面板

## 适用场景

- 在仿真中复现论文的多机器人集群协调实验
- 研究 LLM 作为机器人编队告警/任务规划层的集成方式
- 收集 LLM 决策数据用于后续微调
- 教学演示 MAPF 路径规划与行为树编排

## 场景标签

`科研工具` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Multi-robot simulation on ROS 2 Humble with Nav2 local navigation stack. Runs 20 differential-drive robots in a 2D S
> L55: There is only one launch parameter for LLM selection: `llm_endpoint`.

## 星数曲线

```mermaid
xychart-beta
    title "Innopolis-Robotics-Society/llm_swarm 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-09 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `2a932da10964` · [字段定义](../../DATASET.md)*
