# FlorianBruniaux/flow-lean

⭐ 29 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/FlorianBruniaux/flow-lean) · 个人维护

**给 LLM agent 装的输出控制技能：精简、行动优先、保留证据与风险**

一个以纯 Markdown 技能形式分发的输出控制规则包，可装入 Claude Code、Codex 等 agent 宿主，使回复以结论/命令开头、压缩篇幅、保留可执行步骤与风险说明。提供 detailed/concise/ultra 三档密度切换、Skills used 页脚开关、D1/R1 稳定引用等机制，并附安装验证方法与 30 用例评测套件。README 明确其小型压缩测试不构成通用基准或省钱声明，overlay 部分标注为实验性。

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

- 模型无关的纯 Markdown 技能，可经宿主原生技能机制加载
- 三档密度切换（/flow-lean detailed|concise|ultra）与 80 词目标
- 行动优先结构：首行给命令或结论，保留证据与风险边界
- 提供安装验证清单与行为 canary 测试

## 适用场景

- 让 Claude Code/Codex 的回复少铺垫、直接给可执行命令
- 压缩 agent 输出同时保留风险提示与回滚方案
- 统一多个 LLM agent 的回复结构与密度

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: Adaptive output control for LLM agents: minimal solution, action-first
> L130: developer, or project instructions. The rules are model-agnostic Markdown;

## 星数曲线

```mermaid
xychart-beta
    title "FlorianBruniaux/flow-lean 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 26 --> 30
    line [27, 29, 29]
```

2026-12-04 27 → 2027-01-02 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `a1f0c902d25b` · [字段定义](../../DATASET.md)*
