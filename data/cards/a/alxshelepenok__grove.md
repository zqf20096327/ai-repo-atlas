# alxshelepenok/grove

⭐ 34 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/alxshelepenok/grove) · 个人维护

**为 AI 编码代理提供机器强制工作流协议，消除虚假进度**

Grove 是一套面向 AI 编码代理的工作流协议：任务关闭需提供可验证证据，决策、假设与开放问题持久化在一个版本化推理图中，支持跨会话、跨代理的交接。规则以校验和锁文件中的确定性不变量强制执行，代理无法在没有证据的情况下宣告任务完成。提供 CLI、内置 MCP 服务器与代理技能包，另有一个基于 Tauri/WebGL 的实验性桌面界面（尚未在 macOS 测试）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器强制不变量：无证据不能关闭任务，DoR 由 CLI 在每次状态转换时机械求值
- 类型化推理图（Area/Goal/Theme/Work/Decision/Question/Assumption/Discovery 节点）+ 因果锥查询
- 提供 CLI、内置 MCP 服务器与 drop-in 代理技能包
- Discovery 与 Delivery 双轨并行的工作流方法论

## 适用场景

- 长周期重构或跨多会话功能开发中保持项目状态连贯
- 安全与合规工作需要每个结论有审计轨迹
- 多个代理在不同客户端/模型间接力继续未完成目标

## 场景标签

 · 领域:AI 代理工具/开发工作流

## 证据(README 行号)

> L11:  G raph-driven R easoning O ver V erified E vidence. A formal workflow protocol designed to keep deep, long-running
> L43: Copilot, and any other agent. **Grove includes a CLI, a built-in MCP server, and
> L172: Grove replaces polite prompt instructions with a strict, mechanically enforced

## 星数曲线

```mermaid
xychart-beta
    title "alxshelepenok/grove 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 31 --> 35
    line [32, 34, 34]
```

2026-11-25 32 → 2026-12-24 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5edbf10dfc36` · [字段定义](../../DATASET.md)*
