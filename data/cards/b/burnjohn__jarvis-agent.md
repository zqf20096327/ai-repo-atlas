# burnjohn/jarvis-agent

⭐ 29 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/burnjohn/jarvis-agent) · [官网](https://burnjohn.github.io/jarvis-agent/en/) · 个人维护

**跑在 Claude Code 订阅上的自托管开发 agent：聊天任务到草稿 PR**

自托管的 AI 开发 agent，驱动官方 claude CLI，运行在用户的 Claude Code 订阅上，无需 API key。工作流为：聊天中提交任务→只读收集上下文→生成 spec 供人工批准→分阶段写码、独立 reviewer 审查→引擎自行运行检查→绿了才开草稿 PR，之后通过 GitHub watcher 跟进 CI 与 review 意见并推送修复，绝不自动合并。引擎为 Node 进程，状态存于 Postgres，模型仅通过引擎的 MCP 工具改状态；另支持 Notion/Google Docs 只读取材、Playwright UI 检查与研究报告任务。需 Node 22、pnpm 10 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- spec 先行：每个构建任务停在书面 spec，等待 Approve/Request changes
- 检查由引擎而非模型执行，检查红时不允许开 PR
- PR 开出后持续跟进 CI 与 review 意见直至通过，从不自行合并
- 每轮运行记录模型、时长、token 与名义成本，限额集中在一个配置文件

## 适用场景

- 在聊天里描述功能需求，收到一份已测试的草稿 PR
- 让 agent 对任意 PR 做真实浏览器 UI 检查并出截图
- 对仓库做只读的安全审计或调研并产出带来源的报告
- 个人 VPS 上自托管，代码不出本机

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: Jarvis: your personal AI development agent. A task in chat becomes context, a spec you approve, a plan, code, checks
> L123: The **engine** is a plain Node process that owns all state. Claude only thinks: it is started as `claude -p`
> L135: |State|Postgres 18 with an append-only journal|`compose.yaml`|

## 星数曲线

```mermaid
xychart-beta
    title "burnjohn/jarvis-agent 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 16 --> 30
    line [17, 18, 24, 26, 27, 28, 29, 29]
```

2026-12-07 17 → 2026-12-30 29（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `03377d101767` · [字段定义](../../DATASET.md)*
