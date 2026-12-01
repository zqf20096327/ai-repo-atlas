# leaderiop/SpecForge

⭐ 47 · Rust · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/leaderiop/SpecForge) · 个人维护

**面向 AI agent 的规则编译器：把团队规则变成可强制执行的检查**

用 Rust 编写的确定性编译器：用户以 `.spec` 文件描述实体、链接与规则，编译为带类型校验的图；破坏规则的修改会被拒绝，无 AI 参与、同输入同判定。通过 CLI、MCP、LSP 三种协议供人与 agent 读写图；领域知识由 WASM 扩展（software/product/governance/formal/testing 等）注入，核心不含领域逻辑。单二进制无依赖分发；formal 扩展需 PATH 上有 z3 求解器。供开发者与 AI coding 工作流使用者，把组织知识变成 agent 无法绕过的检查。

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

- 确定性检查引擎：无 AI 参与，同输入同判定
- CLI、MCP、LSP + VS Code 扩展三种接入面
- 内置 software/product/governance/formal/testing 等扩展集，可用 extension SDK 自建领域
- formal 扩展接 SMT 求解器 z3 证明或反驳性质

## 适用场景

- 给 agent 提供被检查的软件规格，引用错误在写入时即被拒绝
- 产品与营销：persona、journey、release 的可查询图
- 受监管行业流程的版本化追溯与 CI 检查
- 为自有业务领域编写扩展，作为业务运行框架

## 场景标签

 · 领域:开发者工具/AI coding 工作流

## 证据(README 行号)

> L11: checked graph. People and AI agents read it and change it through standard protocols (CLI, MCP, LSP), and a
> L63: |**AI models**|Claude or any other agent, driving SpecForge from outside, mostly over MCP|The "brain": bring your o
> L175: **3. Connect your agent.** SpecForge speaks MCP, so any MCP client can read,

## 星数曲线

```mermaid
xychart-beta
    title "leaderiop/SpecForge 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-01"]
    y-axis "stars" 25 --> 49
    line [39, 40, 27, 42, 43, 45, 47, 47]
```

2026-10-29 39 → 2026-12-01 47（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `951cfc89a9ee` · [字段定义](../../DATASET.md)*
