# microsoft/TokenEconomizer

⭐ 9,707 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/TokenEconomizer) · 组织维护

**为编程 Agent 提供经验驱动的黑盒成本控制的插件**

以插件形式为 Claude Code、Codex、GitHub Copilot CLI、Pi 等编程 Agent 降低重复会话成本，不改动 Agent 本身。三种机制：micro-skills 从跨会话重复失败与定期模型审查中沉淀仓库事实并在会话开始注入；tool pruning 通过 Agent 自身设置停用长期未用工具；loop guard 用 judge 模型判断卡死并注入改向提示，不主动终止会话。学习数据保存在本地 ~/.tokeneconomizer，插件自身模型调用走用户已有登录，各机制可开关，失败时会话照常继续。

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

- micro-skills：跨会话沉淀仓库事实，三次确认才注入、被反驳即丢弃
- tool pruning：跨会话统计未用工具并经 Agent 自身设置移除，可一键恢复
- loop guard：judge 模型检测失败循环并注入改向提示，最多每轮 1 次
- 按缓存计价统计成本，包含插件自身模型调用；支持 4 个正式宿主与 7 个实验性宿主

## 适用场景

- 在常用仓库里反复运行编程 Agent 时降低 token 开销
- 阻止 Agent 在同一错误上反复循环
- 减少加载了却从不使用的工具定义带来的请求成本

## 场景标签

 · 领域:AI 编程工具/Agent 基础设施

## 证据(README 行号)

> L33: TokenEconomizer makes coding agents cheaper to run in the repositories you work in often,
> L57: TokenEconomizer is a plugin for **Claude Code**, **Codex**, the **GitHub Copilot CLI** and **Pi**,
> L62: carries on as if it were not installed. Its model calls (the fact proposer, and the judge with the

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TokenEconomizer 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7989 --> 9863
    line [8145, 8167, 8204, 8243, 8281, 8324, 8338, 8369, 8396, 8430, 8455, 8508, 8750, 8886, 8988, 9083, 9241, 9305, 9385, 9452, 9491, 9533, 9576, 9624, 9663, 9688, 9707]
```

2026-11-27 8,145 → 2026-12-26 9,707（+1,562）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `89853b7c3aa2` · [字段定义](../../DATASET.md)*
