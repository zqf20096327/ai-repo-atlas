# marcusquinn/aidevops

⭐ 493 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**面向开发者的跨 AI 编码工具 DevOps 框架与操作层**

aidevops.sh 是一个开源 MIT 许可的 AI DevOps 框架，定位为可跨多个 AI 编码工具运行的操作系统层，包含 17 个主 agent、2,350+ 子 agent、3,150+ 辅助脚本和 110+ 斜杠命令。机制上：按需加载领域指引与 MCP 服务器以节省 token、按 simple/standard/thinking 分层路由任务、为每个会话创建隔离 Git worktree、用确定性钩子执行安全检查。任务、计划与跨会话记忆保存在仓库内。安装支持 Homebrew、npm 与源码部署，通过 aidevops CLI 启动所配置的工具。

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

- 17 个主 agent、2,350+ 子 agent、3,150+ 辅助脚本、110+ 斜杠命令
- provider-neutral 三层任务路由（simple/standard/thinking）控制 token 成本
- 每个交互任务与无头 worker 分配隔离 Git worktree，主分支保持只读
- 多 provider 账号池在触发限流时自动轮换

## 适用场景

- 在多个 AI 编码工具之间统一维护规则、钩子与任务记忆
- 让 AI agent 以无头 worker 形式持续运行并接受 Pulse 调度监督
- 以自然语言驱动从修改到验证、评审、合并的完整开发循环
- 管理多账号 API 池以降低 token 支出

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **aidevops.sh** is a free, open-source AI DevOps
> L79: provider. aidevops is a portable operating layer you can run across harnesses,
> L88: |**Token and tool efficiency**|Every MCP server and skill schema loads into context up front|Single coordinator (**

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 477 --> 494
    line [478, 481, 482, 483, 484, 483, 484, 485, 486, 488, 489, 490, 491, 492, 493]
```

2026-12-03 478 → 2027-01-01 493（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b1bd4e65fca7` · [字段定义](../../DATASET.md)*
