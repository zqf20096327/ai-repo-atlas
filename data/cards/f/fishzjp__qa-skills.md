# fishzjp/qa-skills

⭐ 72 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/fishzjp/qa-skills) · [官网](https://fishzjp.github.io/qa-skills/) · 个人维护 · 中文 README

**给 AI 编程 Agent 装载测试工程技能的框架**

以 Markdown 指令（SKILL.md）+ 共享知识库 core/ 形式分发的 13 个测试 skill，覆盖需求分析、测试策略、用例编写与审查、Playwright E2E、API/pytest 测试、flaky 治理、回归决策、根因分析与项目级 QA 知识库。提供十轴类型决策矩阵与阶段化流水线，产物以文件衔接、支持中断续跑。通过 skills.sh（npx）或仓库 install.sh 安装到 Claude Code、Codex、DeepSeek Harness 等宿主；执行用例需自行准备 Playwright/pytest 等工具与测试环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 个测试 skill + 共享知识库 core/，可跑完整流水线或单步使用
- 十类测试类型决策矩阵与证据分级 E0–E4，记录在可校验的 type_scope 中
- 阶段产出保存为文件，流水线中断后新会话续跑
- qa-memory 维护项目 .qa/ 知识库，支持 AGENTS.md/CLAUDE.md 入口装载

## 适用场景

- 让 Agent 从 PRD 生成可执行测试用例并跑自动化
- 治理时好时坏的 flaky 测试套件
- 需求变更后决定回归哪些用例
- 测试 LLM/prompt/agent/RAG 类 AI 功能

## 场景标签

`浏览器自动化` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9:  面向 AI 编程 Agent 的测试工程 Skill 框架。 从需求澄清、风险决策，到可执行用例、自动化与测试报告。
> L17: 把测试方法、流程与产出标准装进你的 Agent：**13 个测试 skill + 一个共享知识库 `core/`**。可以跑完整流水线，也可以只写用例、审查、测接口或治理 flaky 测试。先看五组真实产出对照，了解安装前后的区别
> L175: 产品以 Markdown 指令、相对路径引用与按需运行的辅助脚本分发。安装器支持 Bash 3.2+；公开脚本支持 Python 3.9–3.14，CI 抽测 Linux 3.9/3.12/3.14 与 macOS 3.12。原

## 星数曲线

```mermaid
xychart-beta
    title "fishzjp/qa-skills 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 48 --> 74
    line [50, 62, 63, 64, 65, 67, 68, 69, 70, 71, 72, 72]
```

2026-11-07 50 → 2026-12-07 72（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `be458cdfa9bd` · [字段定义](../../DATASET.md)*
