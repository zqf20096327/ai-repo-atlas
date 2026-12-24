# tinyhumansai/tinyflows

⭐ 91 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/tinyhumansai/tinyflows) · [官网](https://crates.io/crates/tinyflows) · 个人维护

**面向开发者的 Rust 工作流自动化引擎库**

以 Rust 库 crate 形式提供的工作流自动化引擎：将自动化建模为带类型的 WorkflowGraph 有向图，经校验、编译后由 engine::run 驱动执行。支持条件路由、并行扇出、按数据驱动扇出、合并屏障、逐节点错误处理与重试、人工审批暂停/恢复、检查点持久化。所有外部交互（LLM、HTTP、代码执行、存储）通过宿主注入的 capability traits 完成，crate 本身不绑定任何供应商。许可证为 GPL-3.0-or-later，MSRV 1.85。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- typed workflow graph：校验、编译、每次运行落地到内建状态图运行时
- agent、tool_call、http_request、code、shell、memory 等节点目录
- 人工审批节点与 requires_approval 暂停/恢复门控
- testkit 提供可编程 mock、运行轨迹、断点，并以 JSON 工具形式暴露给 agent

## 适用场景

- 用 Rust 嵌入带人工审批环节的 agent 工作流
- 需要并行扇出与确定性合并的数据处理流水线
- 让 agent 编写并自调试工作流（testkit 工具）

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A Rust-native, host-agnostic workflow automation engine, shipped as a library
> L51:  `switch`, `merge`, `split_out`, `transform`) and capability-backed (`agent`,
> L82: - Host-injected capability traits: `LlmProvider`, `ToolInvoker`, `HttpClient`,

## 星数曲线

```mermaid
xychart-beta
    title "tinyhumansai/tinyflows 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-03", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 84 --> 92
    line [85, 86, 87, 88, 89, 90, 91, 91]
```

2026-11-25 85 → 2026-12-24 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `370e16895ab8` · [字段定义](../../DATASET.md)*
