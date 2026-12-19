# gal-a/qikly

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/gal-a/qikly) · [官网](https://www.qikly.com/) · 个人维护

**从验收标准生成测试套件、再收敛代码的开发者测试工具**

面向自包含 Python 模块的测试工具：先把代码副本逐点植入故障，报告现有测试未察觉的缺口，再从验收标准生成测试套件；标准只交给测试编写 agent，编码 agent 看不到标准，只能通过 pytest 失败输出来修复代码直至测试通过。提供 --score/--scaffold/--tasks 等命令、MCP server 接入与 Claude Skill。需 LLM API key（部分步骤免费），不适用于大型仓库，需 GNU patch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从验收标准生成测试，编码 agent 不接触标准（tests/test_withholding.py 校验泄漏）
- --score 免费无 key 地报告测试未捕获的植入故障
- integration→system→unit 三阶段流程，阶段通过后重跑前序阶段
- 可作为 MCP server 或 Skill 接入 VS Code 与 Claude Code

## 适用场景

- 检查自己或他人（含 AI）写的 Python 模块有哪些行为无测试覆盖
- 为 ETL、计算、校验类模块从验收标准补生成测试
- 在 PR 中只对改动行评估测试缺口

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L87: 3. **`--tasks` runs it.** A test agent writes tests from your criteria before any code is shown
> L109: Built for **self-contained Python modules that transform data**: ETL, merges, calculations,
> L150: qikly takes the answer key away from the student. It writes a test suite from

## 星数曲线

```mermaid
xychart-beta
    title "gal-a/qikly 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 19 --> 44
    line [21, 22, 23, 24, 25, 26, 33, 34, 36, 37, 38, 41, 42, 42]
```

2026-11-20 21 → 2026-12-19 42（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `289f0d5d5e26` · [字段定义](../../DATASET.md)*
