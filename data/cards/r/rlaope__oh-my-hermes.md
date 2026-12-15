# rlaope/oh-my-hermes

⭐ 6,665 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护

**为 Hermes Agent 加装多模型并行协作与工作流路由的操作层**

oh-my-hermes 是构建在 Hermes Agent 之上的独立操作层：将目标拆成节点图并行执行，按工作类别（ultrabrain/deep/visual-engineering 等）为每条通道分配模型链与推理力度，provider 拒绝模型时链式回退；路由器按需加载百余个 omh-* 专家技能，可选启用 LSP 工具，记忆条目需逐条审阅写入。另提供基于 Tauri 的桌面应用整合 Hermes bots 与 Claude Code/Codex。安装依赖 Hermes Agent 本体，支持 curl/Homebrew/npm 等多种途径。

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

- /dag-ulw 将目标转为并行节点图，独立节点验证目标并修复失败节点
- 按类别路由模型链，provider 拒绝时自动回退到下一模型
- 百余个 omh-* 专家技能由路由器按需加载
- 状态带阶段与置信标注，仅当测试/评审/CI 通过才计为 verified

## 适用场景

- 在 Hermes Agent 中并行推进多通道编码任务
- 按任务类别自动选择不同模型与推理力度
- 用 graph 工作流管理调研—计划—执行—验证全流程
- 在桌面端统一管理 Hermes bots 与编码 agent 会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L273: Hermes Agent already runs the loop. OMH decides what goes into it: which
> L299: |🧭 **Mixture-of-models routing**|Every delegated lane lands on a category (model + reasoning effort) at dispatch t

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/oh-my-hermes 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 5630 --> 6759
    line [5724, 5746, 5762, 5786, 5819, 5850, 5938, 5987, 6047, 6064, 6115, 6161, 6202, 6238, 6251, 6298, 6380, 6394, 6420, 6487, 6565, 6596, 6634, 6654, 6665]
```

2026-11-16 5,724 → 2026-12-15 6,665（+941）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `1dbd23dc6d52` · [字段定义](../../DATASET.md)*
