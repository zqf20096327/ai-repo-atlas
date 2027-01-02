# nemo-crypto/QA-Automation

⭐ 107 · TypeScript · 推送 2026-12-06 · [GitHub](https://github.com/nemo-crypto/QA-Automation) · 组织维护 · 中文 README

**面向测试团队的 Agent+Skills 自动化测试工程（Web/API/App）**

以 Playwright、Appium 和 pytest 为执行基础的自动化测试工程，覆盖 Web UI、HTTP API 与 Android/iOS App，包含页面对象、接口契约测试（Zod）、测试报告（HTML/JUnit）与 GitHub Actions CI。AI 部分通过仓库级 Skills 与 agent_runner.py 按 Planner/Generator/Triage 等阶段调用 Codex CLI，完成测试规划、生成、失败诊断与修复；测试代码独立于模型运行，常规回归用固定命令执行，Agent 产物以任务包归档并可核查。真实设备、真实模型任务与远端 CI 尚未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 按 Planner/Generator/Triage 阶段协作，7 份工程级 Skill 文件
- Web/UI 64 项回归用例含订单库存、幂等、并发防超卖等后端专项
- 测试代码独立于模型运行，报告与失败证据可核查归档
- agent_runner.py 支持 --execute 实际调用与任务包记录

## 适用场景

- 为新项目搭建统一的 Web/API/App 自动化测试基线
- 用 Agent 辅助生成接口测试与修复失败用例
- 验证团队 Agent 辅助测试的协作流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: 面向 Web UI、HTTP API 与 Android/iOS App 的自动化测试工程。项目以 Playwright 和 Appium 为执行基础，通过仓库级 Skills 与编码 Agent 协作完成需求分析、测试生成、失败诊
> L44: - **执行可复现**：测试代码独立于模型运行，常规回归通过固定命令执行。
> L80: |Agent + Skill|规划、生成、诊断、修复与任务包记录|真实调用需可用的 Codex 登录环境|

## 星数曲线

```mermaid
xychart-beta
    title "nemo-crypto/QA-Automation 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 56 --> 111
    line [60, 61, 64, 67, 69, 73, 74, 76, 77, 81, 82, 86, 89, 90, 92, 94, 96, 98, 99, 100, 102, 103, 106, 107, 107]
```

2026-12-03 60 → 2027-01-02 107（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `699c99fed4b0` · [字段定义](../../DATASET.md)*
