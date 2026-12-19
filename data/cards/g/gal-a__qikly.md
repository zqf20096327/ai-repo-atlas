# gal-a/qikly

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/gal-a/qikly) · [官网](https://www.qikly.com/) · 个人维护

**从验收标准生成测试套件、以隔离 agent 收敛代码的 Python 测试工具**

基于独立规格驱动开发（ISDD）的 Python 测试工具：先从用户提供的验收标准生成测试，再由一个从不接触这些标准的编码 agent 修复代码副本直到测试通过。--score 通过植入故障评估现有测试的盲区，--scaffold 从 README/文档起草规格任务文件，--tasks 执行三阶段（集成→系统→单元）生成与修复循环并留审计记录。面向转换数据的自包含 Python 模块，不适合已有大型仓库。作为 MCP server 可在 VS Code 与 Claude Code 中调用。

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

- 编码 agent 与验收标准隔离，tests/test_withholding.py 防止泄露
- --score 植入故障逐一检测现有测试未覆盖的行为，无需 API key
- 三阶段运行：集成/系统测试先于代码生成，通过阶段后重跑早期阶段
- 以 MCP server 与 Skill 形式接入 VS Code、Claude Code、Codex

## 适用场景

- 评估我的 Python 模块现有测试会漏掉哪些行为变化
- 让 AI 写代码时不接触验收标准，避免测试与实现同源
- 为 ETL、计算、校验类模块补充集成与系统测试
- 检查我的解析器还会放行哪些错误的输入

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L101: 3. **`--tasks` runs it.** A test-writing agent writes tests from your criteria before any code is shown
> L106: This method is called **Independent Spec-Driven Development (ISDD)**: the tests come from the
> L178: qikly takes the answer key away from the student. It writes a test suite from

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fc28a17ab4b4` · [字段定义](../../DATASET.md)*
