# Guepard-Corp/qwery-core

⭐ 136 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Guepard-Corp/qwery-core) · [官网](https://agent.qwery.run) · 组织维护

**终端里的 AI 数据分析代理：自然语言查询多种数据源**

运行在终端 TUI 中的 AI 数据分析工具：用户以自然语言提问，Qwery 连接数据源、生成 SQL、在本地查询引擎执行并返回答案。内置 DataAgent（分析）与 CodingAgent（构建脚本与应用）两个代理。隐私机制上，行级数据不离开本机，模型仅接触 schema、聚合标量与本地渲染输出；破坏性操作前通过 GFS 分支/快照保护数据库。经扩展支持 PostgreSQL、MySQL、ClickHouse、DuckDB、CSV、Parquet、JSON、Google Sheets、S3、Excel 等数据源。README 声明项目处于活跃开发中，尚未适合生产使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言提问，自动生成 SQL 并本地执行
- 行级数据不出本机，模型仅见 schema 与聚合；敏感列仅可计数
- GFS 提供数据库分支/快照/时间旅行保护破坏性操作
- /models 内配置任意模型提供商（OpenAI 兼容端点）

## 适用场景

- 在终端用自然语言查询数据库和本地文件
- 脚本或 CI 中以 headless 模式执行单轮查询并输出 JSON
- 敏感数据场景下限制模型可见内容后进行分析
- 让 CodingAgent 构建和编辑脚本与应用

## 场景标签

`数据分析` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L30: Qwery is an AI data analyst that lives in your terminal. Ask questions in plain language; Qwery connects to your da
> L56: - **Natural-language querying**: ask in plain language, get SQL automatically.
> L57: - **Privacy-preserving**: a local query engine keeps row data on your machine; only schemas/aggregates reach the LL

## 星数曲线

```mermaid
xychart-beta
    title "Guepard-Corp/qwery-core 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-12-02"]
    y-axis "stars" 133 --> 137
    line [134, 135, 134, 135, 136, 136]
```

2026-10-30 134 → 2026-12-02 136（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cc05b1393a7a` · [字段定义](../../DATASET.md)*
