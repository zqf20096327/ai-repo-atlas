# onyx-robotics/onyx-agent

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/onyx-robotics/onyx-agent) · [官网](https://www.onyxresearch.ai/) · 组织维护

**研究型组织知识图谱：人机协作记录实验并自动运行研究**

Onyx 将组织的实验、数据、硬件、想法与目标记录为知识图谱，由应用（app.onyxresearch.ai）、CLI（onyx）与站点（site runner）协同：基础 agent 研究代码库，var-op 提出假设，worker 将实验放入队列，在各站点的硬件、GPU 或模拟器上运行并评分。用户编写 endpoint 与 scorer 定义实验与判定，通过 research.json 配置运行，支持 simulator gate、记录重评分与 CLI/TypeScript SDK 访问。运行依赖 Claude Code 或 Codex CLI 等编码 agent，消耗其用量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- base/var-op/worker 多角色 agent 团队自动提出并测试假设
- 实验端点（bench/score/guide）+ research.json 声明式配置
- 站点机制：将带机器人、测试台、GPU 或模拟器的机器作为共享实验节点
- CLI 支持 JSON 输出供 agent 调用，并提供 TypeScript SDK

## 适用场景

- 让 agent 团队对机器人控制代码自动做参数寻优与改进实验
- 把实验室硬件注册为共享站点供组织成员跑实验
- 用知识图谱记录组织的实验、数据与研究目标

## 场景标签

`知识图谱` `强化学习` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Onyx is an org-wide research graph: people and AI agents log experiments, data, hardware, ideas and goals. See How i
> L165: - **The agent** (`onyx`) runs the research: a base agent studies your repository, a var-op proposes hypotheses, an
> L53:    onyx research run onyx/research.json     # agents propose and test changes until the minutes are up

## 星数曲线

```mermaid
xychart-beta
    title "onyx-robotics/onyx-agent 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 70 --> 102
    line [72, 73, 74, 86, 100, 100]
```

2026-11-19 72 → 2026-12-18 100（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f6743b94df52` · [字段定义](../../DATASET.md)*
