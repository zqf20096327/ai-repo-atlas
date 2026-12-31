# milatechtransfer/heams

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/milatechtransfer/heams) · [官网](https://milatechtransfer.github.io/heams/) · 组织维护

**AI 智能体记忆系统的开源评测框架**

HEAMS 从五个维度评测 AI 智能体的记忆系统：性能（任务成功、个性化、知识更新）、隐私（信息流动符合情境规范）、安全（抗对抗输入）、用户主权（可查看/编辑/删除记忆与设置保留策略）、效率（token、成本、延迟、存储）。各维度用独立指标并列报告而非合并为单一分数；记忆系统通过统一接口接入，智能体、记忆系统与基准均以 YAML 声明，通过在运行配置中添加实验实现对比。框架由 Mila（Quebec AI Institute）应用机器学习团队与 Mozilla 合作开发，Apache 2.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个维度（性能/隐私/安全/用户主权/效率）并列评测，各维度独立指标不合并打分
- 记忆系统通过通用接口以插件接入（内置 no_memory/in_context，插件 mem0/HippoRAG 2/Letta 等）
- 智能体、记忆系统、基准均以 YAML 声明，对比记忆系统只需在运行配置中增加实验
- 包含隐私包装插件：为任意记忆后端添加保留与召回策略

## 适用场景

- 在接入自有记忆系统前后跑同一组基准对比效果
- 评估记忆系统在隐私泄露、中毒记忆、过期记忆等场景下的表现
- 复现论文中的 67 个运行配置并在自己的记忆系统上重跑

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: HEAMS is an open framework for evaluating memory systems for AI agents
> L23: Each dimension is measured with its own metrics and reported side by side
> L25: systems plug in through a common interface with the agent.

## 星数曲线

```mermaid
xychart-beta
    title "milatechtransfer/heams 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 21
    line [10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 20]
```

2026-12-02 10 → 2026-12-31 20（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9d84e27578e6` · [字段定义](../../DATASET.md)*
