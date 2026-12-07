# syalia-srl/beaver

⭐ 38 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/syalia-srl/beaver) · [官网](https://syalia.com/beaver/) · 个人维护

**本地嵌入式多模型数据库库：无需服务器管理关系/文档/向量/图数据**

基于 SQLite 的纯 Python 嵌入式数据库，以单个可移植 SQLite 文件存储关系数据、文档、向量、图与事件，无需数据库服务器。面向小规模本地使用场景。核心依赖 aiosqlite、numpy、pydantic、rich、typer；线程安全且多进程安全（进程间锁存于文件内），数据库文件可被任意 SQLite 工具打开，提供 Pythonic API 与 Pydantic 模型集成；加密与 HTTP 服务器为可选附加组件。通过 pip 安装，附按章节组织的文档与示例程序。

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

- 单文件支持关系、文档、向量、图与事件五种数据模型
- 标准 SQLite 文件格式，任何 SQLite 工具可打开
- 线程与多进程安全，锁机制存于文件内
- 提供全文/模糊搜索、向量搜索、优先队列、概率草图等能力

## 适用场景

- 小工具本地存储配置、文档与向量而无需部署数据库服务器
- 多进程/多机共享队列、锁与事件回调
- 本地全文搜索与向量检索场景

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: `beaver` is a simple, local, and embedded database designed to manage complex, modern data types without requiring a
> L34:  * Full-text and fuzzy search with filters, vector search and graphs.

## 星数曲线

```mermaid
xychart-beta
    title "syalia-srl/beaver 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-07 37 → 2026-12-07 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `14fefb16b675` · [字段定义](../../DATASET.md)*
