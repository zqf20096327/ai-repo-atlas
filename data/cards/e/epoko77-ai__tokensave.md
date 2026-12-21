# epoko77-ai/tokensave

⭐ 28 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/epoko77-ai/tokensave) · [官网](https://github.com/epoko77-ai/tokensave) · 个人维护 · 中文 README

**Claude Code 多智能体 harness 的 token 成本 lint 审计工具**

针对多智能体 Claude Code harness 的 token 成本优化工具，包含三部分：(1) 10 类别 × 31 子模式的成本反模式分类学（taxonomy.md，附外部引用）；(2) 静态审计脚本 audit.py，对 ~/.claude 全目录应用 9 条规则，约 5 秒完成，零 LLM 调用；(3) 零 LLM 调用的 model_selector.py 决策树，按任务复杂度推荐模型层级。另含 24 行任务→模型矩阵与团队组成矩阵。仅用 Python 标准库，Python 3.10+，无需 pip install。限 Claude Code 布局检测；分类学文档可独立用于设计评审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 10 类别 × 31 子模式的 token 成本反模式分类学，附 JSON 机器可读版本
- 静态审计脚本 audit.py：9 条规则扫描 ~/.claude，约 5 秒，LLM 0 次调用
- model_selector.py 决策树按任务复杂度推荐模型层级，LLM 0 次调用
- 24 行任务→模型矩阵与 8 种 workload × 5 种成本优化模式团队矩阵

## 适用场景

- 审计自己的 Claude Code 多智能体 harness 找出 token 泄漏点
- 为任务选择合适的模型层级以控制 API 成本
- 在编写新 SKILL.md 时按禁用模式清单做检查
- 用分类学文档做多智能体 harness 团队的入门培训

## 场景标签

 · 领域:LLM 基础设施/成本工程

## 证据(README 行号)

> L11: > **멀티에이전트 Claude Code 하네스를 위한 토큰 비용 lint 도구.**
> L29: `tokensave`은 (1) 분류학(10 카테고리 × 31 sub-patterns), (2) 정적 감사 스크립트 `audit.py`, (3) LLM 호출 0회 결정 트리 `model_selector.py`
> L57: |**Audit**|`audit.py` — `~/.claude` 전체에 9개 정적 룰 적용|약 5초, LLM 0회|

## 星数曲线

```mermaid
xychart-beta
    title "epoko77-ai/tokensave 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-09", "2026-12-18", "2026-12-21"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-22 26 → 2026-12-21 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5026a20e7057` · [字段定义](../../DATASET.md)*
