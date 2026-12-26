# sufiaaa07/PM-Agent-Squad

⭐ 11 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/sufiaaa07/PM-Agent-Squad) · 个人维护

**九个 AI 产品经理 agent，把点子从发现推进到上线**

一组以 Markdown agent 文件形式分发的产品管理 agent 集合：9 个核心 agent 覆盖发现、定义、度量、挑战、优先级、上线、沟通、跟进各阶段，另有面向心理健康/医疗等敏感产品的 Trust & Care 专家 agent。每个 agent 有输入检查、交付模板与交接定义，并配套三条工作流。带基于固定测试用例的评测脚本（python3 evals/check.py），CI 验证 agent 输出。主要宿主为 Claude Code（安装脚本拷贝到 ~/.claude/agents），其他 AI 工具可手动复制 system prompt 使用。限制：不接入用户数据源，数字结论依赖输入质量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个核心 agent + 1 个敏感产品专家 agent，覆盖发现到上线全流程
- 每个 agent 含输入检查（缺失时声明 INSUFFICIENT INPUT 而非猜测）与交接定义
- 带固定测试用例的评测脚本与 CI 验证
- 两条完整示例走完全部 agent 输出

## 适用场景

- 用一套 agent 工作流把新功能想法推进到有度量支撑的上线
- 开会前用 Decision Review 工作流快速评审 PRD
- 为心理健康类产品设计含人工交接的安全方案

## 场景标签

`工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An open source team of AI product-management agents that take an idea from discovery to launch.**
> L5: Most AI prompt libraries give you a single "Product Manager" persona. Real product work is a team sport: someone dig
> L66: ## ⚡ Quick start

## 星数曲线

```mermaid
xychart-beta
    title "sufiaaa07/PM-Agent-Squad 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 12
    line [3, 7, 9, 10, 11, 11]
```

2026-12-09 3 → 2026-12-26 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f29986774377` · [字段定义](../../DATASET.md)*
