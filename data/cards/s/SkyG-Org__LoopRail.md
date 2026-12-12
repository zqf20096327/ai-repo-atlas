# SkyG-Org/LoopRail

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/SkyG-Org/LoopRail) · [官网](https://looprails.skyg.ca/) · 组织维护

**面向 agent 的受控工作流运行器：强制检查门与断点续跑**

Looprail 把 agent 的长任务流程写入一个 TOML 文件，由程序而非模型决定步骤顺序、必须通过的检查门、重试/循环上限和何时询问人；agent 负责写代码、评审和判断。一个文件支持终端 TUI、浏览器 Web、程序的 stdio 协议、以及通过 MCP 工具供 agent 调用四种运行方式；运行以后台进程形式存在，记录检查点，中断后可从停止处继续。可选 operator agent 旁观运行、调查失败并建议修复，由人决定是否采纳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 TOML 文件定义步骤顺序、gate 检查门、max_loops 与 on_fail 回退
- 四种前端：终端、浏览器、stdio 协议、MCP 工具
- 检查点记录，中断的运行可从停止处继续
- 模型按 llm 顺序排布，用量达限时自动切换下一个

## 适用场景

- 让 agent 执行代码修改并强制通过 CI 检查后才进入下一步
- 长时间任务中断后从检查点恢复继续跑
- 需要人在关键节点确认的半自动化 agent 流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Looprails are what skills should have always been. A **controlled workflow process** that confines agents to what th
> L52: |Let an agent run looprails|`looprail install`, then the MCP tools|
> L83: |MCP server|The MCP server's tools, states and resources, with a page per tool|

## 星数曲线

```mermaid
xychart-beta
    title "SkyG-Org/LoopRail 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `782e325d2573` · [字段定义](../../DATASET.md)*
