# kurrent-io/kcap

⭐ 42 · C# · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/kurrent-io/kcap) · [官网](https://kcap.ai) · 组织维护

**为工程团队记录并管理 AI 编码代理会话的桌面/CLI 工具**

kcap 在后台记录现有编码代理（Claude Code、Codex CLI、Cursor 等 11 种）的会话转录、子代理树、工具调用、token 用量与 git/PR 关联，并流式传输到桌面应用与 web 仪表盘，提供实时监控、远程代理编排、基于转录的 PR 审查与跨代理共享记忆/MCP 工具。可选云团队工作区或完全本地运行；CLI 为自包含 NativeAOT 二进制，无运行时依赖；本地版默认不上报遥测，云版默认上报伪匿名使用数据且可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动捕获会话转录、子代理树、工具调用、token 用量与 git/PR 链接
- 支持 11 种编码代理，`kcap setup` 自动检测并配置 hooks/扩展/MCP 服务器
- 基于实现转录的上下文感知 PR 审查（kcap review 提供 MCP 工具）
- 云工作区或本地自包含版本可选，本地版默认零遥测

## 适用场景

- 团队实时监控多名成员的 AI 编码代理会话
- 审查 PR 时查看产生该代码的会话转录
- 在一台工作区跨多台机器启动和管理编码代理
- 在代理聊天中搜索历史会话与团队记忆

## 场景标签

 · 领域:开发者工具/AI 编码代理管理

## 证据(README 行号)

> L3: > Observability, orchestration, and shared memory for your AI coding-agent sessions.
> L10: **kcap** records sessions from your existing coding agents and streams them to a desktop app and web dashboard—givi
> L20: - **Shared memory & MCP tools:** Search past sessions, recall team memories, track work items, and sync skills acro

## 星数曲线

```mermaid
xychart-beta
    title "kurrent-io/kcap 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-28", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-18 41 → 2027-01-02 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e54f419c8e6a` · [字段定义](../../DATASET.md)*
