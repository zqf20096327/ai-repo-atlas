# KhanUzeb/agent-management-science

⭐ 3 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/KhanUzeb/agent-management-science) · 个人维护

**帮助 Agent 主管协调与验证多 Agent 工作的可安装技能**

AMS 是一个以 SKILL.md 与参考文档形式安装的 Agent Skill，不含可执行脚本与运行时依赖。它为协调编码与研究 Agent 的主管提供决策指南：判断任务需单 Agent、独立调查还是多个协作 worker；提供验证结果的契约、失败时的检查点与回退恢复流程，以及在不过拟合的前提下测试 harness 改动的方法。无独立 Agent 运行环境时退化为顺序执行。评估协议含 22 个行为场景与 20 个触发用例，但均为测试定义，未做实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 委派/共享/验证的决策规则表，按任务类型选择编排方式
- 独立调查机制：explorers 互不读取结论，verifier 核验实际结果
- 恢复流程：检查点、回溯与有界重试；无独立 Agent 时用顺序 pass
- 评估协议含 22 个行为场景与 20 个触发用例

## 适用场景

- 用 Agent 调查原因不明的间歇性 CI 失败
- 为模糊失败任务组织独立调查与结果验证
- 在不过拟合的前提下测试 prompt 或 harness 改动

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: AMS is an installable Agent Skill for coordinating coding and research agents. It helps a supervisor decide whether 
> L36: AMS guides decisions. The host still controls permissions, isolation, and tool availability. Installing the skill d

## 星数曲线

```mermaid
xychart-beta
    title "KhanUzeb/agent-management-science 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `e71ddd0def15` · [字段定义](../../DATASET.md)*
