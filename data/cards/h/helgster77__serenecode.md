# helgster77/serenecode

⭐ 14 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/helgster77/serenecode) · [官网](https://pypi.org/project/serenecode) · 个人维护

**给 Python 开发者的契约式验证框架，捕捉测试漏掉的缺陷**

SereneCode 是面向 Python 的验证框架：开发者以可执行契约（icontract）或独立参考计算定义预期行为，框架运行测试、用 Hypothesis/CrossHair 生成新输入并搜索违反规则的样例，检查分为 L1-L6 六级（AST 分析、mypy、pytest 覆盖率、属性测试、符号搜索、架构结构）。可通过 pip 安装，提供 CLI 与 MCP 工具，能在编辑器与 CI 中运行同一套检查，并生成 pytest 回归测试文件。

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

- 六级验证体系：AST 规范检查、严格类型检查、测试覆盖率、生成输入契约验证、CrossHair/Z3 反例搜索、跨模块架构检查
- MCP 工具与文件级检查，可接入编辑器与 CI
- 将反例保存为 pytest 回归测试，并标记对契约或参考计算的改动
- weak_postcondition 提示过弱的后置条件，支持参考计算对照

## 适用场景

- 让编码 agent 的修复经契约验证后再合并
- 在 CI 中检查哪些需求缺少测试引用
- 捕捉边界输入（如 1 克包裹）导致的舍入错误

## 场景标签

 · 领域:软件开发工具/测试验证

## 证据(README 行号)

> L11: SereneCode is a verification framework for Python. You define the expected
> L160: 4. During editing, use the MCP file and function tools for focused findings. Choose L1–L2 for static feedback.
> L55: For the published package, use `python -m pip install 'serenecode[mcp]'`

## 星数曲线

```mermaid
xychart-beta
    title "helgster77/serenecode 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4be927278d04` · [字段定义](../../DATASET.md)*
