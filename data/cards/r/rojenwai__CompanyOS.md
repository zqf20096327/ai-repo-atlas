# rojenwai/CompanyOS

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/rojenwai/CompanyOS) · 个人维护

**给 AI-native 公司的开源操作系统：手册+107个AI agent运行时**

仓库分两侧：handbook/ 是给人读的公司运营手册（使命愿景、20个部门手册、20阶段SDLC、17种文档模板、playbooks、创始人指南），ai/ 是给 agent 跑的部分（107个 agent 规格、编排内核、14类记忆系统），runtime/ 读取 agent 规格并按需实例化运行。默认离线使用 mock provider，编排真实但回答为模拟，接入模型后可得真实回答；试用无需 API key，仅需 Python 3.11+。Apache 2.0 许可，附脚手架与结构校验脚本并接入 CI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 107个 agent 规格的 AI C-suite 与 20 个部门，运行时按需实例化
- 编排内核支持选择 agent、并行执行、审查与结果合成
- 默认离线 mock provider，无依赖、无需 API key 即可运行
- 16个 starter kit 覆盖 ai-startup、saas、robotics、fintech 等公司类型

## 适用场景

- 用预置手册和 agent 规格搭建 AI-native 公司的组织与流程
- 让 runtime 编排多个 agent 协作完成工程/产品任务
- 按公司类型选 starter kit 后裁剪部门与 agent 做定制

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L29: **And it runs.** The runtime orchestrates those agents for real — see below.
> L45: The runtime reads the agent specs in ai/agents/ and
> L47: runs independent work in parallel, reviews it, and synthesizes the result. No dependencies, and no

## 星数曲线

```mermaid
xychart-beta
    title "rojenwai/CompanyOS 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-21", "2026-12-26", "2027-01-02"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-12-04 22 → 2027-01-02 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `aba90f2af231` · [字段定义](../../DATASET.md)*
