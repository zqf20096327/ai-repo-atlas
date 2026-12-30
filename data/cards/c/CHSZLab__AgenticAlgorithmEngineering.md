# CHSZLab/AgenticAlgorithmEngineering

⭐ 191 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/CHSZLab/AgenticAlgorithmEngineering) · [官网](https://chszlab.github.io/AgenticAlgorithmEngineering/) · 组织维护

**把 AI agent 变成算法工程优化者的方法论插件**

Agentic Algorithm Engineering (AAE) 是一套以可证伪假设驱动的方法论与技能/插件实现：agent 与用户先约定基准、指标、正确性检查与预算，随后自主运行"假设—实现—实验—裁决"循环，每次被接受的修改产出编号补丁，会话结束生成含指标轨迹与逐假设页面的 HTML/PDF 报告。以 Claude Code 插件或 Codex 技能形式安装，报告生成依赖 Python 3，PDF 版另需 LaTeX。README 还给出社区优化知识库。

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

- 每次实验前给出可证伪假设与预测效果，每次修改后校验正确性断言
- 每个被接受修改输出一个编号 Git 补丁（独立 commit，可用 git am 部分合并）
- 会话产出 PDF/HTML 报告：每假设一页（直觉、预测、改动、测量、裁决）
- 支持 Claude Code 插件与 Codex 技能两种安装方式，附带社区知识库

## 适用场景

- 让 agent 自主优化现有求解器/库在给定基准上的性能
- 需要对 agent 生成的每个改动逐条审查后再合并的团队
- 为算法工程研究（如图划分、最小割）做系统化实验探索

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L53: /plugin install aae --marketplace CHSZLab/AgenticAlgorithmEngineering
> L95: |How it runs|an agent prompted with `program.md`|a Python framework calling language models|a skill or plugin in Cl

## 星数曲线

```mermaid
xychart-beta
    title "CHSZLab/AgenticAlgorithmEngineering 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-30"]
    y-axis "stars" 175 --> 192
    line [176, 178, 179, 183, 184, 186, 187, 186, 187, 189, 191]
```

2026-12-01 176 → 2026-12-30 191（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c92e46a5176d` · [字段定义](../../DATASET.md)*
