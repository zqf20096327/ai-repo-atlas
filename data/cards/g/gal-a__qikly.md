# gal-a/qikly

⭐ 44 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/gal-a/qikly) · [官网](https://www.qikly.com/) · 个人维护

**从验收标准生成测试并用盲测 agent 收敛代码的测试工具**

基于 ISDD（独立规格驱动开发）方法的 Python 命令行工具：先对现有代码做变异测试，向代码副本逐一植入故障，统计现有测试未能发现的遗漏；再由规格 agent 从 README/文档（不读代码）起草验收标准，测试编写 agent 据此生成测试，另一个看不到验收标准的编码 agent 修复代码副本直至测试通过。`--score` 步骤无需模型与 key，可在 CI 中按 PR 运行；带 key 的步骤消耗少量 token 费用。原始文件不被修改。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 变异测试打分：植入故障并统计测试遗漏，无需模型与 key
- 测试从 agent 看不到的验收标准生成，编码 agent 仅凭失败测试修复代码
- CI 集成：`--json`、`--max-missed`、退出码与示例 GitHub workflow
- 支持 `--changed-since` 只对分支改动行植入故障，种子可复现

## 适用场景

- 在 PR 中检查本次改动是否被现有测试覆盖
- 为 AI 编码 agent 产出的代码生成其无法作弊的测试集
- 评估项目测试套件对植入故障的拦截率

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L19: qikly is built on **Independent Spec-Driven Development (ISDD)**, a term introduced in
> L127: **qikly takes the answer key away from the student: the tests come from
> L186: 3. **`--tasks` runs it.** A test-writing agent writes tests from your criteria before any code is shown

## 星数曲线

```mermaid
xychart-beta
    title "gal-a/qikly 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-27", "2026-12-28"]
    y-axis "stars" 24 --> 45
    line [25, 26, 33, 34, 36, 37, 38, 41, 42, 43, 44, 44]
```

2026-11-29 25 → 2026-12-28 44（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b02460a14e88` · [字段定义](../../DATASET.md)*
