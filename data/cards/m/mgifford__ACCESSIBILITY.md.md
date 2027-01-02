# mgifford/ACCESSIBILITY.md

⭐ 91 · CSS · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mgifford/ACCESSIBILITY.md) · [官网](https://mgifford.github.io/ACCESSIBILITY.md) · 个人维护

**为编码 agent 提供无障碍规范的开放格式标准与模板**

定义 ACCESSIBILITY.md 开放格式（与 AGENTS.md 对齐）：一份人与机器可读的清单，记录项目的 WCAG 一致性状态、已知障碍、辅助技术测试情况、issue 分类与 PR 合并门槛等治理规则。提供模板、CI 工作流样例（axe-core/Lighthouse）、pre-commit 配置、可信来源 YAML 注册表与 Copilot 编码 agent 引导工作流。README 标注项目处于实验阶段，内容由 AI 辅助生成且未经充分实践验证。面向项目维护者与贡献者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 人机可读的无障碍承诺清单，覆盖透明披露、运营治理、自动化防护三支柱
- 以 WCAG 2.2 AA 为基线，AAA 作为延伸目标
- 提供 CI 工作流、pre-commit 样例与 Copilot 引导工作流（需订阅）
- 配套 accessibility-skills 仓库提供可安装的 agent 技能

## 适用场景

- 给开源项目添加无障碍承诺与披露文件
- 在 CI/CD 中拦截无障碍回归
- 配置 Copilot/Cursor 等编码助手遵守 WCAG 标准

## 场景标签

 · 领域:软件工程/无障碍

## 证据(README 行号)

> L5: Just as `SECURITY.md` defines how to handle vulnerabilities, **`ACCESSIBILITY.md`** defines the inclusive state of a
> L93: 3. **For AI Agents:** It provides explicit "System Instructions" for LLMs (like Copilot, Cursor, or GPT-4) to ensur
> L110: ### 3. Automated guardrails (the AI bridge)

## 星数曲线

```mermaid
xychart-beta
    title "mgifford/ACCESSIBILITY.md 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2027-01-02"]
    y-axis "stars" 85 --> 92
    line [86, 87, 88, 89, 90, 91, 91]
```

2026-12-04 86 → 2027-01-02 91（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e5797d3df2f3` · [字段定义](../../DATASET.md)*
