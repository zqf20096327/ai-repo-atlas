# Second-Origin/PARTHA

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Second-Origin/PARTHA) · [官网](https://www.partha.uk) · 组织维护

**面向工程师的仓库智能平台：一次分析生成可查询的代码库快照**

PARTHA 将单个仓库版本解析为不可变的快照（ri.v1），所有功能面——架构图、依赖图、工程审查、洞察、文档导出与可选 AI 上下文——从同一快照读取，避免重复解析源码。事实带证据溯源，无法判定时明确声明。AI 为可选项，仅向提供商发送结构化事实与路径，不发送源码字节。自托管运行，开发环境默认 SQLite，未针对多租户部署加固。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 sealed snapshot（ri.v1）作为所有功能面的共享读模型
- 工程审查发现每条附存储的证据片段，无评分或健康度百分比
- 可选 AI 上下文：加密密钥、出口白名单，仅发送结构化事实
- 支持 JSON/Markdown/HTML/PDF 统一导出管道

## 适用场景

- 接手陌生代码库时获得可追溯的架构与依赖视图
- 为团队生成与快照一致的结构化文档
- 在本地审阅代码库结构后再决定是否启用 AI 上下文

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L44: - **Optional AI context** — per-user provider configuration with encrypted keys and a deployment-owned egress allow
> L97: - Safety-conscious AI usage: optional AI is downstream from repository intelligence; it does not become a second in
> L133: > If a feature needs a repository fact, it belongs in the shared engine — never a second parser inside a consumer.

## 星数曲线

```mermaid
xychart-beta
    title "Second-Origin/PARTHA 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1b4b81d5b6cf` · [字段定义](../../DATASET.md)*
