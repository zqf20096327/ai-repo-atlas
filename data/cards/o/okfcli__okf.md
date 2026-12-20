# okfcli/okf

⭐ 36 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/okfcli/okf) · [官网](https://useokf.com) · 个人维护

**供 AI agent 驱动的 OKF 知识目录 Go CLI 工具**

实现 Open Knowledge Format（OKF）v0.2 规范的单二进制 Go CLI：对 markdown + YAML frontmatter 形式的知识 bundle 执行创建、校验、lint、索引生成、搜索、交叉链接图与反向链接查询。为让 AI agent 无需读文档即可操作，提供 okf schema 输出机器可读命令元数据、默认 JSON stdout 输出、带稳定 kind 字段与退出码的结构化错误封装；validate 可输出 SARIF 供 GitHub code scanning 摄取。单个静态二进制、无运行时依赖，声明可校验数百万概念。Apache 2.0 许可，处于早期开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- okf schema 输出全部命令的机器可读元数据（flags/输出格式/退出码）
- 所有命令默认输出 JSON，错误带稳定 kind/code 的结构化封装
- validate 支持 SARIF 2.1.0 输出并集成 GitHub code scanning
- 实现 OKF v0.2 的溯源、信任层级、生命周期与 attested computations 校验

## 适用场景

- 让 AI agent 自主编写、校验并修复知识文档 bundle
- 用 CI 门禁校验每个触及 bundle 的 PR 并自动评论
- 用 AI agent 审计大型 OKF bundle 的链接与元数据健康状况
- 新成员通过 agent 按索引逐级浏览团队知识地图

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: **Agentic-first** means an AI agent can discover, understand, and drive the entire CLI without reading documentatio
> L13: 1. **`okf schema`** - emits a complete machine-readable description of every command: name, description, flags, arg

## 星数曲线

```mermaid
xychart-beta
    title "okfcli/okf 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-20"]
    y-axis "stars" 29 --> 37
    line [31, 30, 31, 33, 34, 36, 36]
```

2026-11-21 31 → 2026-12-20 36（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9f4289cc3d48` · [字段定义](../../DATASET.md)*
