# 3IVIS/buildaharness

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/3IVIS/buildaharness) · [官网](https://buildaharness.com/studio/) · 组织维护 · 中文 README

**为构建可靠 AI agent 提供审批/撤销/限额等控制层组件**

提供一组共享、经测试的组件（harness）：将审批绑定到用户所见内容、撤销、消费限额、不可信文本处理、记忆与校验，用于包裹可执行动作（移动文件、发邮件、花钱）的 AI 应用。可通过浏览器 Studio 使用、作为 npm 库集成到已有 agent 代码，或经网关置于现有 agent 之前；支持从设计文件导出为 LangGraph/CrewAI/MS Agent Framework 项目。全部在浏览器标签内运行，无需安装与账号；包处于 0.x 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 审批绑定到用户所见内容、撤销与消费限额的控制组件
- 浏览器 Studio 内画布式构建、运行与检查小型 AI 应用
- npm 库可嵌入已有 agent，含 11 层控制循环包
- 设计文件可导出为 LangGraph/CrewAI/MS Agent Framework 项目

## 适用场景

- 不装任何东西，在浏览器里构建并检查小型 AI 应用
- 给自己的 agent 代码加上审批、撤销或消费限额
- 在非自己构建的 agent 前加审批、限额与审计记录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: An AI app that can act (move files, send mail, spend money) needs a layer around the model that decides what is
> L16: them in a browser Studio, as libraries, or in front of an agent you already have.
> L37: |Add approval, undo or a spend cap to your own agent code|Libraries|

## 星数曲线

```mermaid
xychart-beta
    title "3IVIS/buildaharness 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ae745a9f9ad6` · [字段定义](../../DATASET.md)*
