# rgctl/rgctl

⭐ 39 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/rgctl/rgctl) · [官网](https://rgctl.io) · 组织维护

**为 LLM 编码 agent 提供代码知识图谱查询的 CLI 工具**

用 Rust 编写的代码知识图谱 CLI：通过 tree-sitter 插件解析 60+ 种语言，一次性索引后以确定性 JSON 输出回答调用链、影响面（blast-radius）、控制/数据流切片、克隆检测、社区划分与 PR 调用路径差异等查询。面向编码 agent 与脚本提供结构化输出与错误信封，附带可装入 Cursor/Claude 等 IDE 的 agent skill 包；人类也可在终端直接使用。需 Rust 1.85+ 源码编译或使用预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引一次后以确定性 JSON 回答传递可达性、影响面、切片等查询
- 60+ 语言插件分两层：23 种 Tier-1 深度分析（含 CFG/PDG）+ 35+ 种 tags.scm 查询
- 捆绑 agent skill 包，一条命令装入 cursor/claude/codex 等 IDE 或 CLI agent
- 支持增量更新（update/watch）、多仓库合并与 Universe 架构可视化

## 适用场景

- 让编码 agent 以少量 token 查询调用关系与改动影响面
- PR 审查时生成调用路径差异与结构化审查报告
- 大型仓库的架构盘点、热点与社区结构分析
- 遗留系统迁移时生成迁移提示路线图

## 场景标签

`知识图谱` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: # rgctl - Code knowledge graph for LLM agents.
> L43: > Index once (`discover`), then ask callers, blast radius, control/data-flow slices, clones, communities, and PR ca

## 星数曲线

```mermaid
xychart-beta
    title "rgctl/rgctl 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 27 --> 40
    line [28, 30, 31, 32, 33, 34, 35, 36, 37, 39, 39]
```

2026-11-15 28 → 2026-12-14 39（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c5ad663d757d` · [字段定义](../../DATASET.md)*
