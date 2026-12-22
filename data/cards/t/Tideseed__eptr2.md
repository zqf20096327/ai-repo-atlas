# Tideseed/eptr2

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Tideseed/eptr2) · [官网](https://robokami.com) · 组织维护

**土耳其电力/天然气市场数据的 Python API 客户端**

非官方的 EPİAŞ 透明度平台 2.0 API Python 客户端，以统一的 call 方法覆盖 236 个数据服务（PTF/SMF 价格、消费、发电、市场操作、不平衡成本等），支持 DataFrame 输出、复合函数、不平衡/KÜPST 成本计算、本地 SQLite 归档与 CLI。附带面向 AI Agent 的工具：MCP 服务器（20 个工具）、AGENTS.md、7 个技能包与可管道的 CLI 输出。需在 EPİAŞ 平台注册获取凭据；README 提示 2027-01-01 起部分数据服务可能停止发布。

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

- 单一 call 模式接入 236 个 EPİAŞ 数据服务，支持土耳其语别名
- 不平衡/KÜPST 成本计算函数自动解析各小时监管参数
- MCP 服务器为任意 MCP 客户端提供 20 个数据工具
- 本地 SQLite 归档（experimental）缓存响应供重复请求本地应答

## 适用场景

- 获取土耳其电力市场日前/实时价格与发电消费数据
- 计算发电商的不平衡价格与 KÜPST 成本
- 通过 MCP 让聊天助手用自然语言查询市场数据
- 无人值守生产环境中批量拉取并本地归档数据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: `eptr2` (**EP**IAS **Tr**ansparency **2**.0) is a Python client for the EPIAS Transparency Platform v2.0 API, cover
> L154: ## Using eptr2 with AI Agents
> L160: Gives any Model Context Protocol client (VS Code agent mode, Claude Desktop/Code, Cursor, …) **20 tools**: prices,

## 星数曲线

```mermaid
xychart-beta
    title "Tideseed/eptr2 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-10", "2026-12-22"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-23 38 → 2026-12-22 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e68f68ef0650` · [字段定义](../../DATASET.md)*
