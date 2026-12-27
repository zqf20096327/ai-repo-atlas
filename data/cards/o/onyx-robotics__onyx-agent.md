# onyx-robotics/onyx-agent

⭐ 101 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/onyx-robotics/onyx-agent) · [官网](https://www.onyxresearch.ai/) · 组织维护

**组织级研究图平台：AI agent 团队自动实验并优化硬件系统代码**

Onyx 是一个组织级研究图平台：人与 AI agent 在同一图上记录实验、数据、硬件、想法与目标。其 autoresearch 机制由多个 agent 角色协作——base agent 研究仓库、var-op 提出假设、worker 在队列上运行实验，实验结果由独立的 scorer 产生指标，运行可被 Ctrl+C 中断后续跑。实验可在本机、实验室机器（机器人、试验台、GPU、仿真器）上通过 site 机制共享执行，机器人实验可强制先过仿真器 gate。需要已有的编码 agent（Claude Code 或 Codex CLI）与 Onyx 组织账号，agent 回合消耗其用量额度。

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

- 多 agent 角色协作：base 研究仓库、var-op 提假设、worker 跑实验
- 实验程序与评分器分离，只有 scorer 的数字算指标
- site 机制把机器人/试验台/GPU/仿真器农场作为共享实验站点
- 提供 CLI（人读表格、agent 读 JSON）、TypeScript SDK 与安装到编码 agent 的 skills

## 适用场景

- 让 agent 团队持续提出并测试控制系统的代码改进
- 把实验室硬件注册为共享站点供组织内其他人的研究跑实验
- 机器人调参先在仿真器上过 gate 再上真机
- 用 CLI 和 SDK 查询与写入组织的研究图谱

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: Onyx is an org-wide research graph: people and AI agents log experiments, data, hardware, ideas and goals. See How i
> L165: - **The agent** (`onyx`) runs the research: a base agent studies your repository, a var-op proposes hypotheses, an

## 星数曲线

```mermaid
xychart-beta
    title "onyx-robotics/onyx-agent 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-26", "2026-12-27"]
    y-axis "stars" 70 --> 103
    line [72, 73, 74, 86, 100, 101, 101]
```

2026-11-28 72 → 2026-12-27 101（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0927caf31e7e` · [字段定义](../../DATASET.md)*
