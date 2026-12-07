# makecindy/cindy-official-plugins

⭐ 41 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/makecindy/cindy-official-plugins) · 组织维护 · 中文 README

**Cindy 插件市场官方插件源码仓与上架审核流程**

Cindy 插件市场全部官方插件（Ghost）的源码仓库，收录 GitHub/GitLab/Notion/Gmail 等数十个插件。对使用者：在 Cindy 客户端内一键安装即可，无需本仓库。对插件开发者：提供从提案、提交标准（.greptile/rules.md）、PR 流程到合入 main 自动提交 Global Plugin Platform、审核后上架的完整路径，并定义 L1/L2/L3 分级审核、沙箱授权、密钥管理与四语言本地化要求。CN 包提交渠道已移除。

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

- 收录全部官方插件的完整源码，PR 合入 main 后自动提交插件市场
- L1/L2/L3 分级审核：CI 验证清单与测试，Greptile + Codex 自动审查安全红线
- 沙箱默认、/secrets 密钥通道、工具描述即契约等安全设计原则
- 插件需提供 zh-CN/en/ja/ko 四语言本地化并通过 node --test 测试

## 适用场景

- 为 Cindy 客户端一键安装官方插件
- 开发并提交自己的插件上架 Cindy 插件市场
- 了解插件审核标准、能力授权与密钥管理规范

## 场景标签

 · 领域:AI 应用/插件生态

## 证据(README 行号)

> L14: This is the source for every official plugin (Ghost) in the
> L22:  CN package submission has been removed. Merging to `main` automatically submits

## 星数曲线

```mermaid
xychart-beta
    title "makecindy/cindy-official-plugins 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 7 --> 44
    line [10, 29, 31, 32, 33, 32, 35, 36, 38, 39, 40, 41, 41]
```

2026-11-07 10 → 2026-12-07 41（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `92f1e8f5dea0` · [字段定义](../../DATASET.md)*
