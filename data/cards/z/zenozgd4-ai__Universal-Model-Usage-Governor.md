# zenozgd4-ai/Universal-Model-Usage-Governor

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/zenozgd4-ai/Universal-Model-Usage-Governor) · 个人维护

**面向 AI agent 与开发者的模型用量治理 Skill 与规范**

UMUG 是一套模型无关（provider-neutral）的用量治理规范与工具包，当前 V1 以行为化 Skill 形式分发：将 SKILL.md 复制到 agent 环境即可使用。核心机制包括：执行报告把不可验证项标记为 unknown 而非静默省略、限制未知时默认并发 1 的保守策略、token/成本预算、重试与退避规则、检查点保存进度，以及 provider-profile/usage-policy/execution-report 三类模板。README 明确声明 V1 不是运行时控制器，无法管控平台内部调用；V2 策略执行网关为后续独立层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 执行报告格式将未知项标记为 unknown 并附证据分类
- 限制未知时默认并发 1 与保守安全系数（0.50）
- token/上下文预算、重试退避与检查点实践
- 附可复现本地实验（mock provider 仿真、A/B agent 审计、合规陷阱问答）

## 适用场景

- 为 coding agent 或自动化系统设置调用节奏与 token 预算
- 长时任务中用检查点保存进度并诚实上报未验证部分
- 按模板记录 provider 已验证限额并生成执行报告

## 场景标签

 · 领域:LLM 基础设施/用量治理

## 证据(README 行号)

> L7: The same honesty applies to limits. When a provider limit is unknown, UMUG defaults to concurrency 1 and a conservat
> L22: V1 is a behavioral Skill: reusable guidance an agent follows. It is not a runtime controller and cannot control hid
> L30: - Conservative request pacing and concurrency defaults (concurrency 1 when limits are unknown)

## 星数曲线

```mermaid
xychart-beta
    title "zenozgd4-ai/Universal-Model-Usage-Governor 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `aa116f150caf` · [字段定义](../../DATASET.md)*
