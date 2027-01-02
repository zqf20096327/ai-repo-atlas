# Ekaterina-nikitin/agentgpt

⭐ 665 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Ekaterina-nikitin/agentgpt) · [官网](https://ekaterina-nikitin.github.io/agentgpt/) · 个人维护

**面向 Windows 开发者的自然语言浏览器自动化 agent 框架**

面向 QA 自动化工程师的浏览器自动化框架：用户以自然语言写下目标，框架将其分解为可检视的命名步骤树，随后按步骤执行网页操作（登录、表单提交、数据拉取）。关键机制包括任务分解视图、元素选择器检查与断点后从失败节点恢复、逐步确认模式、运行日志与转录导出，以及可复用的 agent 定义导出供团队共享。README 以访谈形式组织，未给出安装命令，仅链接到外部参考页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言目标自动分解为可检视的步骤树
- 选择器失效时从失败步骤恢复而非重跑整个目标
- 运行转录可导出为日志文件用于留证
- 完成的运行可导出为可复用 agent 定义

## 适用场景

- 把重复的回归检查交给浏览器 agent 执行
- 自动化客户门户的表单提交与数据拉取
- 团队共享可复用的自动化任务定义

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Agentgpt - Autonomous Browser Automation Framework on Windows 10/11
> L25: Most mornings I write one or two goal prompts and let the agent walk through a portal while I watch the action log.

## 星数曲线

```mermaid
xychart-beta
    title "Ekaterina-nikitin/agentgpt 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 628
    line [42, 182, 266, 372, 435, 498, 563, 575, 575]
```

2026-12-24 42 → 2027-01-02 575（+533）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e5e41bc2fabd` · [字段定义](../../DATASET.md)*
