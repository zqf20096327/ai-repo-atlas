# MINNNNNNN9/no-bluff-muse-skills

⭐ 8 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MINNNNNNN9/no-bluff-muse-skills) · 个人维护 · 中文 README

**为 Muse agent 提供完成验证、证据审查与根因调试的技能包**

面向 Muse agent 的三个技能集合：proof_of_work 在报告完成前要求声明主张、复现问题并运行附带 checker 脚本（自动检测 npm/cargo/go/pytest 等测试命令、汇总 git diff、扫描新增行中的密钥与调试残留）；evidence_code_review 要求每条审查发现附触发输入与观察输出；root_cause_debugging 规范假设记录与二分定位。支持 .nobluff.toml 项目级配置，附安装脚本、linter、53 个单元测试与 CI 模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- verify.py 自动检测 12 类测试命令并验证声称文件存在，输出 VERIFIED/FAILED/INCONCLUSIVE 三态退出码
- skill 禁止在非 VERIFIED 状态下报告 done 而不说明未验证范围
- PR 模式固定 head SHA、本地起草，未经用户批准不发布
- 发布无差异的评测结果（null results）而非宣称提升

## 适用场景

- 让 AI agent 完成编码任务后附可复现的完成证据
- 对代码审查发现要求附带触发输入与观察输出
- 排查 bug 时按假设竞争与二分流程定位根因
- 在 git pre-commit 钩子中运行 staged 变更验证

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: the summary always reads the same. NoBluff is a small set of
> L19: ## The three skills
> L83: Then start a new Muse conversation so the skill list refreshes.

## 星数曲线

```mermaid
xychart-beta
    title "MINNNNNNN9/no-bluff-muse-skills 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 5, 7, 8, 8]
```

2026-12-26 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `62781c3b578c` · [字段定义](../../DATASET.md)*
