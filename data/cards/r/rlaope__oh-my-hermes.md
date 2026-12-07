# rlaope/oh-my-hermes

⭐ 6,420 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rlaope/oh-my-hermes) · [官网](https://omher.app/) · 个人维护 · 中文 README

**为 Hermes Agent 提供多模型并行分道的操作层**

oh-my-hermes 是构建在 Hermes Agent 之上的操作层，不修改也不替换 Hermes 本体。它将用户目标拆成节点图并行执行，每个分道按工作类别（模型+推理强度）路由到对应模型链，provider 拒绝时自动切换下一个模型；内置百余个按需加载的 omh-* 专家技能、LSP 工具、带审计的长期记忆，并以测试/评审/CI 通过作为 done 的判定。提供 CLI（curl/brew/npm/bun 安装）与 omher desktop 桌面应用，依赖 Hermes Agent 运行。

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

- /dag-ulw 将目标拆为并行节点图，失败节点先修复再报告
- 按类别路由模型链，provider 拒绝时自动 fall through
- 百余个 omh-* 专家技能由 router 按需以工具调用加载
- omher desktop 桌面端聚合 Hermes bots 与编码 agent 会话

## 适用场景

- 把大任务拆成并行分道，各分道用不同模型执行编码工作
- 统一管理各分道使用的模型与推理强度配置
- 在桌面端同时查看多个编码 agent 的会话与终端

## 场景标签

`Agent 记忆` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: **oh-my-hermes** is an operating layer for Hermes Agent.
> L87: > Hermes Agent by Nous Research The agent OMH runs on. OMH is an independent, unofficial layer on top.
> L296: |🧭 **Mixture-of-models routing**|Every delegated lane lands on a category (model + reasoning effort) at dispatch t

## 星数曲线

```mermaid
xychart-beta
    title "rlaope/oh-my-hermes 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3472 --> 6688
    line [3740, 5242, 5366, 5475, 5557, 5634, 5672, 5702, 5724, 5746, 5762, 5786, 5819, 5850, 5938, 5987, 6047, 6064, 6115, 6161, 6202, 6238, 6251, 6298, 6380, 6394, 6420]
```

2026-11-07 3,740 → 2026-12-07 6,420（+2,680）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f90d8d0cc7a1` · [字段定义](../../DATASET.md)*
