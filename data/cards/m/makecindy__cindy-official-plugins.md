# makecindy/cindy-official-plugins

⭐ 43 · JavaScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/makecindy/cindy-official-plugins) · 组织维护 · 中文 README

**Cindy 插件市场官方插件源码仓：提交合入即自动上架**

Cindy 插件市场全部官方插件（Ghost）的源码仓库，收录约 30 个插件，覆盖邮件（Gmail/163/QQ 等）、云服务（GitHub/Notion/Google 系列）、图像生成、设备模拟、模型任务分发等。面向两类人群：Cindy 用户经客户端一键安装；插件开发者按 PR 流程提交，CI 校验清单与本地化，Greptile+Codex 自动审查，合入 main 即提交 Global Plugin Platform，审批通过后上架。要求四语言 locale、DCO 签名，并按 L1/L2/L3 分级审查。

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

- 收录约 30 个官方插件：邮件、GitHub/GitLab/Gitea、Notion、Google 全家桶、Web 搜索等
- 插件经 PR 合入 main 后自动提交 Global Plugin Platform，审批通过即上架
- 三级审查体系（L1 快速通道/L2 边界变更/L3 仓库治理）配合 Greptile+Codex 自动审查
- sandbox 默认隔离、/secrets 通道与 node.secretBindings 的密钥所有权规范

## 适用场景

- 在 Cindy 客户端一键安装邮件、代码托管、搜索等官方插件
- 为 Cindy 编写新插件并提交到官方市场
- 参考 ghost.json 规范了解插件的能力声明与密钥管理方式

## 场景标签

 · 领域:AI Agent 插件生态

## 证据(README 行号)

> L14: This is the source for every official plugin (Ghost) in the
> L22:  CN package submission has been removed. Merging to `main` automatically submits
> L69: ||Decision Gate|`decision-gate`|Decides by your rules: picks a model when a new task starts and judges before an au

## 星数曲线

```mermaid
xychart-beta
    title "makecindy/cindy-official-plugins 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 31 --> 44
    line [32, 33, 32, 35, 36, 38, 39, 40, 41, 42, 43, 43]
```

2026-11-13 32 → 2026-12-12 43（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5396f286e7a4` · [字段定义](../../DATASET.md)*
