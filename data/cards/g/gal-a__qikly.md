# gal-a/qikly

⭐ 43 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/gal-a/qikly) · [官网](https://www.qikly.com/) · 个人维护

**从验收标准生成测试套件并驱动代码收敛的 Python 测试工具**

基于独立规格驱动开发（ISDD）：从验收标准生成测试，编码 agent 全程不接触这些标准。--score 通过在代码副本中植入缺陷（变异测试）报告现有测试遗漏项；--scaffold 从文档起草规格任务文件；--tasks 由测试 agent 写测试、独立编码 agent 修复代码直至测试通过，不修改用户文件。步骤 2、3 需 LLM API key（Gemini/Anthropic/OpenAI）。适用于自包含 Python 数据处理模块，暂不适合大型既有仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 变异式缺陷植入检测测试盲区，操作代码副本不改原文件
- 规格与代码隔离：编码 agent 永远看不到验收标准
- 可作为 MCP server 接入编码 agent，并提供 Skill
- 固定种子、并行 worker、95% 置信区间等可复现采样选项

## 适用场景

- 评估 AI 编码 agent 所写代码的测试遗漏率
- 为 ETL、计算、校验类 Python 模块补测试
- 在 CI 中对 PR 变更行做缺陷植入评分

## 场景标签

`代码生成` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L126: 2. **`--scaffold` drafts the spec** as a task file. With a key, a spec agent answers each
> L197: qikly runs as an MCP server, tested in VS Code and Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "gal-a/qikly 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 23 --> 44
    line [24, 25, 26, 33, 34, 36, 37, 38, 41, 42, 43, 43]
```

2026-11-26 24 → 2026-12-25 43（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c3bc370d3034` · [字段定义](../../DATASET.md)*
