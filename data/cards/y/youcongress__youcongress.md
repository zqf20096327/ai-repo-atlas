# youcongress/youcongress

⭐ 19 · Elixir · MIT · 推送 2026-12-24 · [GitHub](https://github.com/youcongress/youcongress) · [官网](https://youcongress.org) · 组织维护

**AI 治理来源引语数据库+可委托投票的参与平台**

非营利开源平台，围绕有来源的引语、政策提案与声明建立记录，每条链接带立场（支持/不明/反对）及来源保真、相关性、立场三类核验历史，初始聚焦 AI 治理。参与层支持直接投票与通过私人 Council 的委托投票：按保存顺序检查人选名单，首个适用名单的多数立场决定委托票，直接投票优先且委托不传递链式生效。提供 CSV 数据集下载、公共 MCP 端点与 agent 摄取核验工作流。Elixir/Phoenix 实现，需 PostgreSQL，本地以 mix phx.server 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录保留引语、作者、来源、日期及关联提案/声明链接与立场
- Council 委托投票：多名单按序检查、直接投票优先、委托不链式
- 提供 CSV 数据集下载、公共 MCP 端点与 Scoped API keys
- 代码 MIT、结构化标注 CC BY 4.0 双重许可说明

## 适用场景

- 跟踪带来源的 AI 治理引语与声明立场
- 通过自定义人选名单实现委托式投票
- 通过 MCP 端点或 API 贡献并核验引语

## 场景标签

 · 领域:AI 治理/公共参与平台

## 证据(README 行号)

> L3: YouCongress.org is a non-profit, open-source platform for sourced quotes, policy proposals, and claims, with an init
> L10: - Use the public MCP endpoint with the tool documentation. Scoped API keys enable authenticated contributions.
> L21: Install Elixir/Erlang and PostgreSQL, then:

## 星数曲线

```mermaid
xychart-beta
    title "youcongress/youcongress 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-23", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1e9a9114e840` · [字段定义](../../DATASET.md)*
