# onyx-robotics/onyx-agent

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/onyx-robotics/onyx-agent) · [官网](https://www.onyxresearch.ai/) · 组织维护

**组织级科研图谱：AI agent 团队自动发现硬件系统的代码改进**

Onyx 由三部分组成：托管知识图谱与任务队列的 app、在本机运行研究的 agent CLI（onyx）、以及在硬件机器上执行实验的 site（onyx-site）。用户编写端点脚本与 research.json，base agent 研究仓库、var-op 提出假设、worker 按队列在硬件上运行实验并回传指标。依赖已登录的编码 agent（Claude Code 或 Codex CLI），按其用量计费；无硬件实验可不部署 site。CLI 输出表格或 JSON，另提供 npm SDK 与技能文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- base/var-op/worker 多角色 agent 团队提出并测试假设
- site 驱动真实硬件执行实验并回传 METRICS 指标
- CLI 支持 --json 输出与多组织 profile，附 npm SDK
- onyx setup 向 Claude Code/Codex 安装技能文件

## 适用场景

- 让 agent 团队对控制算法仓库做自动超参调优
- 在实验室硬件上排队执行并记录实验指标
- 用组织知识图谱沉淀实验、数据与想法

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3: Onyx is an org-wide research graph: people and AI agents log experiments, data, hardware, ideas and goals. See How i
> L143: - **The agent** (`onyx`) runs the research: a base agent studies your repository, a var-op proposes hypotheses, an

## 星数曲线

```mermaid
xychart-beta
    title "onyx-robotics/onyx-agent 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 69 --> 102
    line [71, 72, 73, 74, 86, 100, 100]
```

2026-11-13 71 → 2026-12-12 100（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `97e85289dcd7` · [字段定义](../../DATASET.md)*
