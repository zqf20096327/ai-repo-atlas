# alxshelepenok/grove

⭐ 34 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/alxshelepenok/grove) · 个人维护

**为 AI 编码代理提供机器强制工作流协议与推理图**

面向长周期、多会话 agent 项目的形式化工作流协议：任务需可证伪证据才能关闭，决策、假设、问题持久化在带类型边的推理图中，状态以带校验和的 lockfile 存储并由确定性不变量强制执行。通过 CLI、内置 MCP server 与 agent skill 包集成到工作区，另有实验性桌面界面（Tauri + WebGL）。`grove next`/`grove packet` 机械式路由下一步所需上下文，支持因果锥分析。AGPL 3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务须附可证伪证据记录才能标记完成，防止虚假进度
- 推理图持久化决策/假设/问题，支持跨 agent、跨客户端交接
- grove packet 按需注入上下文并计算因果锥与脆弱度评分
- 提供 CLI、MCP server 与 drop-in skill bundle 三种接入方式

## 适用场景

- 多会话长期重构时保持 agent 对项目状态的一致认知
- 安全与合规工作需要每条结论可审计追溯
- 一个 agent 中途停止后另一个 agent 从已验证状态续做

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11:  G raph-driven R easoning O ver V erified E vidence. A formal workflow protocol designed to keep deep, long-running
> L43: Copilot, and any other agent. **Grove includes a CLI, a built-in MCP server, and

## 星数曲线

```mermaid
xychart-beta
    title "alxshelepenok/grove 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-13", "2026-12-02", "2026-12-08"]
    y-axis "stars" 29 --> 35
    line [30, 31, 32, 34, 34]
```

2026-11-08 30 → 2026-12-08 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `57b75f0cc463` · [字段定义](../../DATASET.md)*
