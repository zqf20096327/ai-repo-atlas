# fuatcankoseoglu/unity-api-mcp

⭐ 64 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/fuatcankoseoglu/unity-api-mcp) · [官网](https://www.fuatcankoseoglu.com/) · 个人维护

**给 AI 编码代理提供 Unity API 精确查询的 MCP 服务器**

MCP 服务器，向 AI 代理提供 Unity API 文档查询：按关键词检索、返回方法签名全量重载、解析命名空间、输出类参考卡与弃用警告。覆盖 Unity 6（按 minor 流分库）、2023、2022 LTS，约 4.25 万条记录，数据库每周自动重建，首次运行下载 20-30 MB SQLite 库，每次查询 <15ms。支持 Claude Code、Cursor、Windsurf 等 MCP 客户端，无需安装 Unity，也可用 ingest 依赖从本地 Unity 安装自建数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个 MCP 工具：API 检索、签名重载、命名空间解析、类参考、弃用警告
- 覆盖 Unity 6 / 2023 / 2022 LTS，每周自动检测新版本并重建数据库
- SQLite 数据库查询 <15ms，含约 500 条弃用警告
- 支持 pip/uvx 安装及本地 Unity 安装自建数据库（ingest）

## 适用场景

- 让 AI 代理写 Unity 代码时核验 API 签名与命名空间，避免幻觉
- 检查代码中使用的 Unity API 是否已弃用及替代方案
- 在无 Unity 安装的环境下查询多版本 Unity API 文档

## 场景标签

 · 领域:游戏开发/开发者工具

## 证据(README 行号)

> L12: **MCP server that gives AI agents accurate Unity API documentation. Prevents hallucinated signatures, wrong namespa
> L14: Supports **Unity 6** (one database per minor stream), **Unity 2023**, and **Unity 2022 LTS**. Works with Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "fuatcankoseoglu/unity-api-mcp 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 63 --> 66
    line [65, 64, 64]
```

2026-12-27 65 → 2027-01-02 64（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e52d57df0dcb` · [字段定义](../../DATASET.md)*
