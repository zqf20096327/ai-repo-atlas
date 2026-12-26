# DataPupOrg/DataPup

⭐ 310 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/DataPupOrg/DataPup) · [官网](datapuporg.github.io) · 组织维护

**免费开源跨平台数据库客户端，内置自然语言写 SQL 的助手**

基于 Electron 的桌面应用，支持 macOS/Windows/Linux，连接 PostgreSQL、MySQL、MariaDB、ClickHouse 服务器及 SQLite、DuckDB 本地文件。功能包括自然语言生成 SQL 的内置助手 Biscuit、带表列感知自动补全的 SQL 编辑、表格浏览与就地编辑、查询历史/保存查询、导出 CSV/JSON/SQL、只读连接防写入、八种主题。助手可选并使用用户自己的 API key；尚无安装包，需 Git 与 Node.js 22.12+ 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言提问，助手查表并生成 SQL，失败时提供修复
- SQLite/DuckDB 本地文件 + 四种服务器数据库连接
- 只读连接拒绝写入，行数据共享默认关闭
- API key 与密码经系统钥匙串加密

## 适用场景

- 用自然语言探索不熟悉的数据库表结构并生成查询
- 日常浏览、编辑表数据并导出查询结果
- 对只读连接做安全的临时数据排查

## 场景标签

`代码生成` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: DataPup is a free, open source desktop app for exploring databases on macOS, Windows and Linux. Ask Biscuit, the bui
> L42: - **Make it yours.** Eight themes, and a switch that turns Biscuit into a plain assistant.
> L46: The assistant is optional and uses your own API key for OpenAI, Claude, Gemini or OpenRouter. When you ask a questi

## 星数曲线

```mermaid
xychart-beta
    title "DataPupOrg/DataPup 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-10", "2026-12-18", "2026-12-26"]
    y-axis "stars" 309 --> 313
    line [311, 312, 311, 310, 310]
```

2026-11-27 311 → 2026-12-26 310（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6b6c199ec70a` · [字段定义](../../DATASET.md)*
