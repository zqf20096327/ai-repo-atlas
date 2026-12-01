# trustabl/agent-reliability-rules

⭐ 72 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/trustabl/agent-reliability-rules) · 组织维护

**Trustabl 扫描器读取的 agent 可靠性检测规则包**

本仓库以 YAML 形式存放 Trustabl 扫描器在扫描时解析的检测规则，引擎本身不内嵌规则，每次扫描时从本仓库解析并缓存（支持离线回退与版本固定）。覆盖十个规则包：Claude Agent SDK、Claude skills、OpenAI Agents SDK、Google ADK、MCP 服务器、LangChain/LangGraph、CrewAI、AutoGen、Pydantic AI、Vercel AI SDK，作用域分工具、agent、子 agent、skill 与仓库五级。仓库含 manifest.yaml 模式门控与规则编写约定；规则威胁模型说明在 trustabl-rulebook 仓库。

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

- 十个 SDK 规则包，覆盖 tool/agent/subagent/skill/repo 五种作用域
- 引擎扫描时解析规则并记录 commit SHA 到 ScanID，可版本固定与离线使用
- manifest.yaml 的 schema_version 门控防止新旧引擎/规则包错配
- 提供 trustabl rules validate/pull 等规则管理命令

## 适用场景

- 为 Trustabl 扫描器获取或固定某个版本的检测规则
- 按规则模式为本仓库编写新的 agent 可靠性检测规则
- 离线环境下用缓存规则包执行扫描

## 场景标签

 · 领域:AI agent 开发工具/可靠性检测

## 证据(README 行号)

> L7: The detection rule packs the Trustabl scanner reads at scan time. Apache-2.0,
> L19: safety, and security defects in agent code. The engine resolves them from this
> L31: trustabl scan ./repo              # resolves the latest rules, caches, scans

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-rules 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-27", "2026-12-01"]
    y-axis "stars" 60 --> 74
    line [61, 62, 64, 61, 67, 68, 73, 72, 72]
```

2026-10-29 61 → 2026-12-01 72（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7d3d13873c54` · [字段定义](../../DATASET.md)*
