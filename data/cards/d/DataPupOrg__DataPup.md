# DataPupOrg/DataPup

⭐ 310 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/DataPupOrg/DataPup) · [官网](datapuporg.github.io) · 组织维护

**带 AI 助手的跨平台数据库桌面客户端**

基于 Electron 的免费开源桌面数据库客户端，支持 macOS/Windows/Linux。核心为连接并浏览多种数据库：SQL 编辑（带表/列自动补全）、表格筛选排序与就地编辑、查询历史与保存、导出 CSV/JSON/SQL、只读连接拒绝写入。内置可选助手 Biscuit：用自然语言提问，其查找表结构并生成 SQL，失败时可提供修复；使用用户自己的 API key，默认不共享数据行。安装包未签名，也可从源码运行。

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

- 自然语言生成 SQL 的内置助手 Biscuit，查询失败可给出修复
- 支持 PostgreSQL/MySQL/MariaDB/ClickHouse/SQLite/DuckDB 六种数据库
- 只读连接模式拒绝写入，API key 用系统钥匙串加密
- 导出 CSV/JSON/SQL，八种主题

## 适用场景

- 不想手写 SQL 时用自然语言查询数据库表
- 日常浏览、筛选和编辑数据库中的数据
- 以只读方式安全探查生产库

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: DataPup is a free, open source desktop app for exploring databases on macOS, Windows and Linux. Ask Biscuit, the bui
> L41: The assistant is optional and uses your own API key for OpenAI, Claude, Gemini or OpenRouter. When you ask a questi

## 星数曲线

```mermaid
xychart-beta
    title "DataPupOrg/DataPup 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-10", "2026-12-18", "2026-12-27"]
    y-axis "stars" 309 --> 313
    line [311, 312, 311, 310, 310]
```

2026-11-28 311 → 2026-12-27 310（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `810ad1a46ab5` · [字段定义](../../DATASET.md)*
