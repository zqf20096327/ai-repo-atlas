# dickzsh26/simplis-agent-bridge

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dickzsh26/simplis-agent-bridge) · 个人维护 · 中文 README

**让 AI Agent 通过 MCP 自动驱动 SIMetrix/SIMPLIS 电路仿真**

面向 Windows 上合法授权的 SIMetrix/SIMPLIS（≤9.1）商业 GUI 的本地自动化工具链：提供 30 工具的 FastMCP stdio 服务器，支持 POP/AC/TRAN 仿真驱动、补偿器闭环自动调参、Monte Carlo/Corner 扫描、基于 YAML 拓扑规格的确定性原理图生成与增量修补，以及层次化 .sxcmp 组件构建与 WYSIWYG HTML 编辑器。不修改用户原始原理图，每次仿真在隔离副本上进行。零 GUI 的只读工具可在未打开 GUI 时运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 工具 FastMCP stdio 服务器，默认零监听端口
- YAML 拓扑→确定性布局编译器生成原理图，避免 LLM 坐标错误
- 闭环补偿器自动调参（log 空间 Nelder-Mead + E24 吸附）与 S/Z/FRA 三轨稳定性归因
- 仿真在 workdir/<job_id>/ 隔离副本上进行，零源污染

## 适用场景

- 让 Claude Code/Cursor 等 Agent 客户端自动运行电路仿真并提取 Bode/瞬态指标
- 对开关电源补偿器做自动调参与 Monte Carlo 扫描验证
- 从 YAML 拓扑规格确定性生成闭环 Buck/LLC 原理图
- 对现有 .sxcmp 层次组件做非破坏性解析、编辑与同步

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Local AI Agent automation, closed-loop compensator auto-tuning, Monte Carlo / corner sweeping, and deterministic s
> L22: 4. **30-Tool Local MCP Server (`stdio`) + Design-First Sizing, S/Z/FRA Stability & Hierarchical `.sxcmp` Lifecycle*
> L64: ## Local MCP Server (30 Tools)

## 星数曲线

```mermaid
xychart-beta
    title "dickzsh26/simplis-agent-bridge 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `16449104ad77` · [字段定义](../../DATASET.md)*
