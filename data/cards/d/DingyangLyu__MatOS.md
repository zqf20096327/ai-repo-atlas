# DingyangLyu/MatOS

⭐ 49 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/DingyangLyu/MatOS) · [官网](https://github.com/bjzgcai) · 组织维护 · 中文 README

**材料科研的 agent 操作系统：组合科学资产执行可核查研究工作流**

面向材料研究的 agent 系统：用户描述研究任务后，系统从版本化的科学资产图（数据/知识/工具/技能/角色/工作流六类）组合能力，经有状态自适应工作流（九类节点、DAG 与状态机执行、快照与事件台账支持长任务恢复）执行，并将执行记录与反馈经评审写回资产。含浏览器工作区与 DeepSeek Harness 引擎，默认模型 DeepSeek-V4-Flash，可通过 DEEPSEEK_BASE_URL 接入兼容网关。以 ./deploy.sh 一键部署，支持多用户团队模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层六类的版本化科学资产图与六种类型化关系
- 九类节点的有状态工作流：快照、事件台账、人工审批、可恢复长任务
- 证据驱动的资产演化：critic/editor/reviewer 流程加双重验收
- 附 MatTools、SciAgentGym、ResearchClawBench 基准运行入口

## 适用场景

- 让 agent 端到端完成从文献到报告的材料研究任务
- 管理课题组共享的可复用研究方法与工具资产
- 在共享服务器上以多用户模式运行长时科研工作流
- 复现或评分材料学 agent 基准

## 场景标签

`科研工具` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: MatOS is an **agent operating system for materials research**. Materials studies run for days, cross literature, co
> L26: - **Stateful adaptive workflows** — nine node types, DAG and state-machine execution, MAP and LOOP, retries, pauses
> L30: - **DeepSeek Harness engine** — DeepSeek Harness (MIT) runs the agent loop and native tools. DeepSeek-V4-Flash is t

## 星数曲线

```mermaid
xychart-beta
    title "DingyangLyu/MatOS 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 24 --> 51
    line [26, 28, 31, 35, 38, 39, 41, 42, 43, 44, 45, 48, 49, 49]
```

2026-11-19 26 → 2026-12-18 49（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1f7b4678d4d1` · [字段定义](../../DATASET.md)*
