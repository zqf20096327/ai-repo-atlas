# proxysoul/Empryo

⭐ 1,686 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/proxysoul/Empryo) · [官网](https://empryo.com/) · 组织维护

**面向开发者桌面、终端与 CI 的 AI 编程 harness**

Empryo 是一个 AI 编码 harness，覆盖桌面应用、终端与无头 CI 三种运行形态。机制上先映射仓库结构，通过 AST 与 LSP 按符号（函数/类）精确编辑代码，再自动检测并运行 typecheck、lint 与测试命令验证改动，并按项目记录决策与历史 bug。安装方式为脚本一键安装（macOS/Linux/Windows）。限制：仓库仅含 SoulForge v2 核心与引擎代码，v3 及之后的桌面应用为私有专有开发，使用 Empryo License 1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于仓库地图先读后改，通过 AST 与 LSP 按符号编辑代码
- 自动安装语言服务器并检测项目的测试/lint/typecheck 命令
- 同一 agent 与代码地图在桌面、终端、无头 CI 三种形态运行
- 同回合内自行运行检查并修复

## 适用场景

- 在终端或 CI 中让 agent 按符号精确重构代码
- 让 AI 改动后自动跑 typecheck/lint/测试并修复
- 跨项目保存决策与 bug 记忆辅助后续开发

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L29: Then connect a model and prompt. Code intelligence works out of the box: Empryo maps your code, installs the langua
> L33: - **It reads the map first.** It knows what an edit will touch before it makes it.
> L56: This repository contains the public SoulForge v2 core and engine code under its existing license. It is not the ful

## 星数曲线

```mermaid
xychart-beta
    title "proxysoul/Empryo 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1620 --> 1692
    line [1626, 1628, 1631, 1633, 1632, 1634, 1640, 1644, 1645, 1646, 1650, 1652, 1658, 1659, 1662, 1663, 1665, 1669, 1675, 1676, 1681, 1683, 1686]
```

2026-11-19 1,626 → 2026-12-18 1,686（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fb80accbb3aa` · [字段定义](../../DATASET.md)*
