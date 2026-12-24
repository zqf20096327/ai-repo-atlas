# rgctl/rgctl

⭐ 48 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/rgctl/rgctl) · [官网](https://rgctl.io) · 组织维护

**为编码 Agent 提供代码知识图谱查询的 CLI 工具**

将代码仓库一次性索引为内存映射的列式知识图谱快照，之后以毫秒级回答符号引用、调用链、控制/数据流、安全漏洞可达性与 PR 影响等问题，输出带 schema_version 的紧凑 JSON。通过两层混合 CPG 按需懒计算函数内深层数据流；自带 4 个 Agent Skill 包，可通过一条命令安装到 39 种编码 Agent 适配器（Cursor、Claude Code 等）。提供 macOS/Linux/Windows 预编译二进制与 Rust 源码构建（1.99+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引一次生成 .rgctl/graph.snapshot.bin 快照，零拷贝 mmap 查询
- 两级 Hybrid CPG：全仓发现快而内存有界，函数级 CFG/PDG 按需懒计算
- OSV/CVE 可达性分诊并导出 SARIF 2.1.0 与 OpenVEX
- 内置 4 个 Agent Skill，适配 39 种编码 Agent 并提供结构化 JSON 错误恢复契约

## 适用场景

- 让编码 Agent 精确回答传递调用、blast-radius 等结构问题
- CI 门禁中检查 PR 引入的调用路径回归
- 对 lockfile 做 CVE 可达性分诊并生成威胁模型
- 规划 javax→jakarta 类结构性迁移路线

## 场景标签

`编码 Agent` `知识图谱` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L21: `rgctl` indexes a repository once into a memory-mapped columnar knowledge graph (`.rgctl/graph.snapshot.bin`) and a
> L153: Install the bundled **4-skill agent pack** (`rgctl`, `rgctl-review`, `rgctl-migrate`, `rgctl-vuln`) and slash comm
> L64: rgctl install --skill --tools cursor,claude,codex,antigravity,agents

## 星数曲线

```mermaid
xychart-beta
    title "rgctl/rgctl 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 30 --> 49
    line [31, 32, 33, 34, 35, 36, 37, 39, 47, 48, 48]
```

2026-11-25 31 → 2026-12-24 48（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fcd67542d8be` · [字段定义](../../DATASET.md)*
