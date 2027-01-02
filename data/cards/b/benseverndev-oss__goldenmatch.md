# benseverndev-oss/goldenmatch

⭐ 144 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/benseverndev-oss/goldenmatch) · [官网](https://docs.bensevern.dev/) · 个人维护

**零配置实体解析库：把杂乱记录合并成稳定黄金实体**

面向 Python/TypeScript/SQL 的实体解析与主数据工具：读取 CSV 或数据表，自动选择精确/模糊/概率（Fellegi-Sunter）/LLM 打分配置，将重复记录合并为带稳定 entity_id、逐字段溯源、merge/split 与哈希链审计日志的黄金实体记录。提供 customer_360 读取视图、Bloom-filter 隐私保护记录链接、自检报告与 Web 工作台。计算引擎基于 Arrow 与 Rust 内核，状态层默认 SQLite 可换 Postgres。部分能力（customer_360、来源注册层）README 标注为仍在落地中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零配置匹配，输出可检查、可复用的 result.config
- 黄金实体带稳定 UUIDv7 id、逐字段溯源与 merge/split
- 支持 Fellegi-Sunter、模糊、精确与可选 LLM 打分器
- Python、TypeScript(WASM)、Postgres/DuckDB SQL、70+ MCP 工具多端呈现

## 适用场景

- 合并 CRM、账单系统与表格中重复的客户记录
- 为下游系统提供跨批次稳定的客户唯一 id
- 跨机构在不共享原始数据的前提下做记录链接

## 场景标签

 · 领域:数据工程/主数据管理

## 证据(README 行号)

> L5: Zero-config entity resolution for Python. Point it at a CSV or a table: it chooses how to match, shows you what it c
> L151: - **Beats the expert, out of the box.** On messy customer records, the opt-in Fellegi-Sunter engine beats hand-tun

## 星数曲线

```mermaid
xychart-beta
    title "benseverndev-oss/goldenmatch 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-14", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 139 --> 146
    line [140, 141, 142, 143, 144, 145, 144, 144]
```

2026-12-04 140 → 2027-01-02 144（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5174414ecab5` · [字段定义](../../DATASET.md)*
