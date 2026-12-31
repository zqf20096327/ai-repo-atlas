# subhi229/self-updating-model-router

⭐ 9 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/subhi229/self-updating-model-router) · 个人维护

**为 AI 编码 Agent 按实时榜单自动选模型与订阅配额的路由技能**

以 SKILL.md 形式分发的 Agent 技能：每次子 Agent 启动前运行 pick.py，按任务类型（coding/research/legal 等）从 Artificial Analysis 榜单打分选模型，并在多个订阅间按 pace 用量均衡分配工作。榜单保存 7 天后自动刷新（免费档每日 100 请求，每次刷新约 4 请求），超过 14 天未刷新则附带警告。支持 T3 Code、Claude Code、Codex 等宿主，安装方式为 git clone 到技能目录并软链，运行依赖 Python 3.9+ 且无第三方包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取实时 Artificial Analysis 排行榜，7 天以上自动刷新
- 按任务类型与难度分级选模型：top scorer 或近优最便宜项
- 按 pace 在多个订阅间均衡用量，90% 用量窗口跳过
- --count 分摊并行子 Agent，--council 取三家厂商榜首复核

## 适用场景

- 多份 AI 订阅并行使用时自动分摊配额避免某一份先用尽
- 让 Claude Code/Codex 子 Agent 自动选用当下榜单最优模型
- 新模型发布后无需手动改模型列表即可被路由采用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An agent skill that picks the best model and effort for every subagent, using live Artificial Analysis rankings, a
> L97: |**T3 Code**|every provider T3 connects: Claude, Codex, Cursor, OpenCode, Antigravity|`delegate_task` (`--env t3`, 
> L107: git clone https://github.com/subhi229/self-updating-model-router.git ~/.agents/skills/model-router

## 星数曲线

```mermaid
xychart-beta
    title "subhi229/self-updating-model-router 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 10
    line [4, 5, 9, 9]
```

2026-12-10 4 → 2026-12-31 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `465aec92bc76` · [字段定义](../../DATASET.md)*
