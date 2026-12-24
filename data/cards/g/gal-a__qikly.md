# gal-a/qikly

⭐ 43 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/gal-a/qikly) · [官网](https://www.qikly.com/) · 个人维护

**从验收标准生成测试套件的 Python 测试工具，以 MCP 供编码代理使用**

基于 ISDD（独立规格驱动开发）方法的测试工具：从验收标准生成测试套件，编码代理始终看不到这些标准。工作流为 --score 定向植入故障并报告现有测试未覆盖的缺口，--scaffold 由规格代理从 README/文档起草任务文件，--tasks 由测试代理写测试、独立编码代理在副本上修复代码直至收敛。支持以 MCP server 形式在 VS Code、Claude Code 中调用，并提供 Skill 安装。适用对象为自包含的 Python 数据变换模块，尚不适用于大型既有仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- --score 定向植入故障（mutation testing）并输出测试未覆盖的行为问题
- --tasks 分离测试代理与编码代理，标准只给测试方，并保留完整审计记录
- 以 MCP server 运行（uvx 启动），可在 Claude Code / VS Code 中由编码代理调用
- 三阶段收敛：integration→system 先于代码生成，unit 最后生成，过段回滚重跑

## 适用场景

- 检查自己或他人编写的 Python 模块现有测试遗漏了哪些行为
- 为 ETL/计算/校验类模块从验收标准生成独立测试套件
- 把 qikly 接入编码代理，让其按 withheld 标准被验证
- 对 pull request 变更行单独评分测试覆盖

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L101: 3. **`--tasks` runs it.** A test-writing agent writes tests from your criteria before any code is shown
> L160: qikly runs as an MCP server, tested in VS Code and Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "gal-a/qikly 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 21 --> 45
    line [23, 24, 25, 26, 33, 34, 36, 37, 38, 41, 42, 43, 43]
```

2026-11-25 23 → 2026-12-24 43（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1a99ce197506` · [字段定义](../../DATASET.md)*
