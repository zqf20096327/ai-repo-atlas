# 2akouwu/reverify

⭐ 1,370 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/2akouwu/reverify) · 个人维护

**让 AI 的逆向工程结论经确定性工具核验的 MCP 服务与 CLI**

面向使用 AI 做二进制逆向（也含普通源码等价性检查）的开发者的核验层：模型提出结构或行为声明，纯 Python 工具链（PE/ELF/Mach-O 解析、x86/x64/ARM/ARM64 反汇编、CPU 模拟、AOB 扫描等）将其与实际字节对照，返回 VERIFIED/REFUTED/INCONCLUSIVE 及证据；可选安装 capstone/unicorn/lief/Z3/angr 升级引擎。以 MCP 服务器 + CLI 形式提供，含按信息量加权的评分、跨上下文重置的 ledger 状态与多轮 fresh-session 编排（orchestrate）。限定授权逆向场景。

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

- 声明→确定性工具核验→VERIFIED/REFUTED/INCONCLUSIVE 带证据的验证回路
- 纯 Python 核心可选升级 capstone/unicorn/lief/Z3/angr 引擎
- 按信息量加权（--min-information），平凡验证不计为 grounded
- ledger 按二进制 SHA-256 持久化已验证/已证伪事实，跨 compaction/clear 恢复
- MCP 服务器（re_verify_claim/re_ledger）+ CLI 双形态

## 适用场景

- 让 Claude Code/Cursor 等 agent 在逆向时只能报告经工具核验的结论
- CI 中对 AI 重建的结构/算法做门禁（任一声明被证伪即退出非零）
- 长任务跨上下文重置后从已验证事实恢复，不重复已证伪的猜测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L26:  truth, not trusted, and only what survives becomes a fact (`reverify verify`, or the MCP
> L70: - **Agent-native** — ships as an MCP server, so Claude Code, Cursor, and other agents can call

## 星数曲线

```mermaid
xychart-beta
    title "2akouwu/reverify 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1345 --> 1370
    line [1347, 1348, 1350, 1351, 1352, 1353, 1354, 1356, 1357, 1358, 1361, 1362, 1365, 1363, 1364, 1363, 1362, 1363, 1365, 1366, 1368, 1368]
```

2026-11-20 1,347 → 2026-12-19 1,368（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 mid · 依据 README sha `16bc9afda3f2` · [字段定义](../../DATASET.md)*
