# Tideseed/eptr2

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Tideseed/eptr2) · [官网](https://robokami.com) · 组织维护

**面向能源市场用户的土耳其 EPİAŞ 透明平台 API Python 客户端**

非官方 Python 客户端，封装 EPİAŞ 透明平台 v2.0 API 的 236 个服务，覆盖土耳其电力与天然气市场的价格（PTF/SMF）、消费、发电、生产计划、市场操作与失衡成本。统一 call 调用模式、类型化包装函数、复合函数与失衡/KÜPST 成本计算器；支持 CLI 输出 JSON/CSV、实验性本地 SQLite 归档。附带面向 AI agent 的 MCP 服务器（20 个工具）、7 个 SKILL.md 技能与 AGENTS.md 指南。凭据需在 EPİAŞ 平台注册获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 call 模式访问 236 个 API 服务，支持土耳其语别名
- MCP 服务器提供 20 个工具，兼容 VS Code/Claude/Cursor 等客户端
- 失衡价格与 KÜPST 成本计算器，按小时解析全部监管参数
- CLI 管道式输出（stdout 数据/stderr 诊断/非零退出码）

## 适用场景

- 获取并分析土耳其电力市场价格、消费与发电数据
- 计算风电/光伏等机组的失衡与 KÜPST 成本
- 通过对话式助手查询市场清算价等数据
- 将平台数据接入无人值守的数据管道并本地归档备份

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: `eptr2` (**EP**IAS **Tr**ansparency **2**.0) is a Python client for the EPIAS Transparency Platform v2.0 API, cover
> L152: `eptr2` ships provider-agnostic tooling — nothing is tied to one model vendor. There are three ways to use it, dep
> L154: ### 1. Chat assistants — connect the MCP server

## 星数曲线

```mermaid
xychart-beta
    title "Tideseed/eptr2 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-12-10", "2026-12-11"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-12 38 → 2026-12-11 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9c983e4eedeb` · [字段定义](../../DATASET.md)*
