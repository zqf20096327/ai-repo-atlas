# leaderiop/SpecForge

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/leaderiop/SpecForge) · 个人维护

**把组织规则编译成确定性校验图的 MCP 工具，供 AI agent 遵守**

一个用 Rust 编写的确定性编译器：用户以 .spec 文件描述实体、关联与规则，SpecForge 编译为带类型检查的图，任何违反规则的修改（无论来自人还是 agent）都会被拒绝。核心不带领域知识，靠 WASM 扩展（@gsd/core、@code/core、Rust/JavaScript 语言包等）注入词汇与规则；内置 GSD 规划框架与代码事实采集，可追踪每个需求由哪个测试证明。通过 CLI、MCP、LSP/VS Code 三种界面读写，支持扩展注册表分发；未内置的领域（如医药 GxP）需自行编写扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性编译：无 AI 参与，同输入必得同判定，违规修改被拒绝
- MCP/LSP/CLI 三种界面，AI agent 与人共用同一图并接受同一校验
- WASM 扩展机制声明领域词汇与规则，自带 GSD、代码事实、Rust/JavaScript 语言包
- specforge trace 显示每个需求的证明状态（proven/failed/no_test）

## 适用场景

- 用 GSD 词汇把需求/里程碑/阶段作为受检实体管理，替代散落的 Markdown
- 让编码 agent 通过 MCP 读写并遵守团队的规格与规则
- CI 中运行 specforge check --strict 拦截破坏规则的提交
- 为需求与测试建立可追溯映射（哪个测试证明哪条需求）

## 场景标签

 · 领域:开发者工具/AI agent 工作流

## 证据(README 行号)

> L11: checked graph. People and AI agents read it and change it through standard protocols (CLI, MCP, LSP), and a
> L174: **3. Connect your agent.** SpecForge speaks MCP, so any MCP client can read,
> L237: |MCP server (`specforge mcp`)|Shipped|AI agents read, query and edit the graph|

## 星数曲线

```mermaid
xychart-beta
    title "leaderiop/SpecForge 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 46 --> 54
    line [47, 49, 50, 51, 52, 53, 53]
```

2026-12-04 47 → 2027-01-02 53（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `baff35ed119f` · [字段定义](../../DATASET.md)*
