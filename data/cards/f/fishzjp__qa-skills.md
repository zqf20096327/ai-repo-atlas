# fishzjp/qa-skills

⭐ 70 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/fishzjp/qa-skills) · [官网](https://fishzjp.github.io/qa-skills/) · 个人维护 · 中文 README

**为 AI 编程 Agent 提供测试工程技能的 13-skill 框架**

以 Markdown 指令与辅助脚本分发的测试工程 Skill 框架，含 13 个测试 skill 和共享知识库 core/，覆盖需求分析、测试策略、用例编写与审查、Playwright E2E、API 测试、探索性测试、Bug 根因、回归、flaky 治理、qa-memory 知识库与 AI 系统测试。阶段产出保存为文件以衔接流水线，支持 Claude Code、Codex、DeepSeek Harness 等宿主；安装依赖 skills CLI（Node.js）或 Git/Bash 脚本，不附带 Playwright/pytest 等执行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 个测试 skill + 共享知识库 core/，可跑完整流水线或单步使用
- 十轴类型决策矩阵与 E0–E4 证据分级的范围决策
- 阶段产物落盘衔接，支持中断续跑与跨会话 qa-memory
- README 附带历史 On/Off 对照实验数据与口径边界说明

## 适用场景

- 让 Agent 对一个需求从 PRD 产出可执行测试用例
- 把已有用例转为 Playwright 自动化并执行
- 治理 flaky 用例并沉淀项目测试经验
- 测试 LLM/prompt/RAG 类功能并构建评测集

## 场景标签

`浏览器自动化` `编码 Agent` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L9:  面向 AI 编程 Agent 的测试工程 Skill 框架。 从需求澄清、风险决策，到可执行用例、自动化与测试报告。
> L17: 把测试方法、流程与产出标准装进你的 Agent：**13 个测试 skill + 一个共享知识库 `core/`**。可以跑完整流水线，也可以只写用例、审查、测接口或治理 flaky 测试。先看五组真实产出对照，了解安装前后的区别
> L167: 产品以 Markdown 指令、相对路径引用与按需运行的辅助脚本分发。安装器支持 Bash 3.2+；公开脚本支持 Python 3.9–3.14，CI 抽测 Linux 3.9/3.12/3.14 与 macOS 3.12。原

## 星数曲线

```mermaid
xychart-beta
    title "fishzjp/qa-skills 星数(近 16 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30"]
    y-axis "stars" 48 --> 72
    line [52, 53, 54, 55, 56, 57, 50, 62, 63, 64, 65, 67, 68, 69, 70, 70]
```

2026-10-28 52 → 2026-11-30 70（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `099a8d7409f9` · [字段定义](../../DATASET.md)*
