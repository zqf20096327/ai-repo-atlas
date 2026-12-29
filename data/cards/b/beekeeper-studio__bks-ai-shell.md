# beekeeper-studio/bks-ai-shell

⭐ 13 · TypeScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/beekeeper-studio/bks-ai-shell) · 组织维护

**Beekeeper Studio 插件：分析数据库并生成 SQL 查询**

Beekeeper Studio 的插件，让用户以对话方式请 AI 分析数据库结构并生成 SQL 查询，在 Beekeeper Studio 5.3 及以上版本中运行。开发通过 git clone 源码并构建，生产部署用 pnpm build。README 安全说明指出其通过 direct-browser-access 头在浏览器端调用 Anthropic API，API key 会暴露于前端，作者提示该方式适用于 demo、生产环境存在风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式分析数据库并生成 SQL 查询
- 以 Beekeeper Studio 插件形式运行（需 5.3 或更新版本）
- 通过 Anthropic API 直接从浏览器调用

## 适用场景

- 在 Beekeeper Studio 内让 AI 帮忙写 SQL 查询
- 让 AI 分析数据库结构辅助理解表关系

## 场景标签

`聊天机器人` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Ask AI to analyze your database and generate SQL queries.
> L16: Finally, open Beekeeper Studio 5.3 or newer (or restart the app).

## 星数曲线

```mermaid
xychart-beta
    title "beekeeper-studio/bks-ai-shell 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `d4081129f003` · [字段定义](../../DATASET.md)*
