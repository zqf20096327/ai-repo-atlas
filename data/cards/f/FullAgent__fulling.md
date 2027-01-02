# FullAgent/fulling

⭐ 2,451 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/FullAgent/fulling) · [官网](https://fulling.ai) · 个人维护 · 中文 README

**面向文档与关系型数据的 AI 数据代理：问答、溯源、建看板**

API-first 的数据服务：用户用自然语言跨 PDF、表格与 PostgreSQL 表提问，系统返回带来源引用的证据，可将分析保存为可定时刷新的数据看板与工作流。关键机制包括模型网关集中管理推理调用、语义目录统一指标定义、类型化计划校验后编译参数化 SQL、权限引擎按字段与区域限制数据访问。注意：文档检索与看板的 MVP 需 mvp 配置启用，V1 未发布，README 提供的是本地合成数据的 Rust 示例，持久化与 UI 为计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言跨合同、表格与数据库提问，答案可溯源到原始页面/单元格
- 模型网关集中管理视觉、抽取、嵌入与重排推理，可限制供应商与数据区域
- 权限引擎默认拒绝，字段级限制作用于 join、过滤与分组
- 分析保存为数据/过程/视图三份独立版本化对象

## 适用场景

- 用自然语言分析合同与客户数据并生成每周刷新的看板
- 要求每条分析结果都能追溯到原始文档证据
- 在租户权限边界内让 agent 执行受控的数据查询与写入

## 场景标签

`数据分析` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An API-first, AI-native data service for documents and relational data.**
> L8: Bring your own agent client. Use the HTTP API to retrieve evidence for your
> L18: > **Unreleased V1.** Run P0–P2 locally. The Rust server provides HTTPS discovery, PostgreSQL authentication, policy

## 星数曲线

```mermaid
xychart-beta
    title "FullAgent/fulling 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2444 --> 2452
    line [2445, 2446, 2447, 2450, 2451, 2451]
```

2026-12-04 2,445 → 2027-01-02 2,451（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8e46a2cb8494` · [字段定义](../../DATASET.md)*
