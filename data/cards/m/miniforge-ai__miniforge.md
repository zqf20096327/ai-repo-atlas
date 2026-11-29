# miniforge-ai/miniforge

⭐ 60 · Clojure · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/miniforge-ai/miniforge) · 组织维护

**自主软件工厂：写一份 spec，自动产出带 PR 的完整开发流程**

Miniforge 是一个自主软件开发系统，用户用自然语言或 EDN 写 spec，由多个专用 agent（Planner/Implementer/Tester/Reviewer/Releaser）按探索-计划-实现-验证-评审-发布-观察的流水线协作，生成代码、跑测试并开启 PR。通过四层嵌套控制循环（团队循环、内部循环、观察循环、元循环）治理执行：策略门禁校验每个产物，预算上限（token/成本/时间）作为硬停止，发布后 PR 监视器可自主处理评审意见。基于 Babashka/Clojure 构建，需外部 LLM CLI 后端与容器运行时，全流程目前端到端支持 Clojure 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层嵌套控制循环：团队协作、阶段内生成-校验-修复、PR 监视、元 agent 治理
- 策略门禁（语法/lint/无密钥/测试通过/覆盖率）与 token/成本/时间预算硬停止
- 每个阶段产出 evidence bundle，决策可追溯
- 发布后监视器最长自主运行 72 小时，处理评审反馈并尝试合并

## 适用场景

- 写一份 spec 让 agent 团队完成功能开发并开出 PR
- 对小型明确改动走 Quick Fix 流程快速修复
- 需要预算限制与决策留痕的自治开发流程治理

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Miniforge is an autonomous software factory. You describe what you want in plain English or structured EDN.
> L8: Miniforge plans the work, writes the code, runs tests, reviews itself, and opens a PR. No prompt engineering. No
> L23: A team of agents does the work; a tight inner loop enforces quality at every step.

## 星数曲线

```mermaid
xychart-beta
    title "miniforge-ai/miniforge 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-29"]
    y-axis "stars" 48 --> 61
    line [51, 52, 49, 52, 53, 54, 58, 60, 60]
```

2026-10-27 51 → 2026-11-29 60（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b9b4fc0bc16d` · [字段定义](../../DATASET.md)*
