# makecindy/cindy-official-plugins

⭐ 45 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/makecindy/cindy-official-plugins) · 组织维护 · 中文 README

**Cindy 插件市场官方插件源码仓与合入即上架的发布流程**

该仓库存放 Cindy 插件市场中全部官方插件（Ghost）的源码，并承担外部贡献入口：普通用户通过 Cindy 客户端一键安装即可，无需本仓库；插件开发者按贡献流程提交 PR，合入 main 后自动提交至 Global Plugin Platform，经审批后对兼容客户端可见。README 定义了三级评审流程（L1 例行更新/L2 边界变更/L3 仓库治理）、四条安全设计原则、四语言本地化与 DCO 签署要求。CN 包提交通道已移除。收录插件覆盖邮件、网盘、日历、代码托管、模型评测等类别。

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

- 合入 main 自动提交插件包到 Global Plugin Platform，审批后上架
- 分级评审：L1 快速通道、L2 边界变更、L3 仓库治理
- 要求 ghost.json 声明最小能力集，常规插件在隔离沙箱运行
- 收录 30+ 官方插件（GitHub/Gmail/Notion/模型评测等）

## 适用场景

- 为 Cindy 客户端扩展邮件、网盘、代码托管等能力
- 向插件市场提交自己开发的插件
- 参考官方插件源码学习插件开发规范

## 场景标签

 · 领域:AI Agent 插件生态/开发工具

## 证据(README 行号)

> L14: This is the source for every official plugin (Ghost) in the
> L22:  CN package submission has been removed. Merging to `main` automatically submits
> L74: ||AgentCompass|`agentcompass`|Hands independent work to the model that fits it: a model profiles the task through C

## 星数曲线

```mermaid
xychart-beta
    title "makecindy/cindy-official-plugins 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-24", "2026-12-28", "2027-01-02"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 45, 45]
```

2026-12-04 41 → 2027-01-02 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ac709dafe5c7` · [字段定义](../../DATASET.md)*
