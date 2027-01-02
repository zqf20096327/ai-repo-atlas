# study8677/architecture-copilot

⭐ 94 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/study8677/architecture-copilot) · 个人维护 · 中文 README

**给 Claude Code/Cursor/Codex 用户的架构引导 skill，写码前想清楚架构**

一个安装到 AI 编程工具中的 skill 包：新项目场景下通过八个阶段的持续提问（灵魂六问、信封估算、质量取舍、决策追问、反挑战）引导用户在写代码前收敛出架构图、数据模型、ADR、瓶颈预警与演进路线；已有项目场景则先读取代码与配置，输出证据表与高杠杆改进清单并附架构护栏。提供 Claude Code 目录、Cursor 规则、Codex 原生三种形态，中英双语，自带评测语料与质量检查脚本，离线样例仅依赖 Python 标准库。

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

- 八个阶段（0-7）的持续提问引导流程，改编自 awesome-architecture 方法论
- 产出架构全景图（ASCII）、数据模型、ADR 决策记录与演进路线
- 已有项目先读代码取证再输出『已观察/推断/未知』证据表与 Top 3 改进
- 自带评测语料、结构与漂移检查脚本和 CI 验证

## 适用场景

- 开新项目前通过对话想清楚边界、规模与取舍
- 接手陌生仓库时从代码还原架构并排序技术债
- 架构演进评审时生成 ADR 与可执行的架构护栏

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 一个给 **Claude Code / Cursor / OpenAI Codex** 用的「架构共创 + 真实仓库体检」skill。
> L110: |🧭|**architecture-copilot**(本仓库)|**能力**:把上面那套知识,变成一个能在 Claude Code/Cursor/Codex 里**主动引导你**的 skill。|

## 星数曲线

```mermaid
xychart-beta
    title "study8677/architecture-copilot 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 89 --> 94
    line [90, 91, 92, 93, 93]
```

2026-12-04 90 → 2027-01-02 93（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e0391f6f45bf` · [字段定义](../../DATASET.md)*
