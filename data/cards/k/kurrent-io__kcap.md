# kurrent-io/kcap

⭐ 42 · C# · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/kurrent-io/kcap) · [官网](https://kcap.ai) · 组织维护

**为工程团队记录并编排 AI 编码代理会话的工具**

kcap 以后台守护进程形式记录现有编码代理的会话内容（转录、子代理树、工具调用、token 用量、git/PR 关联），并流式呈现到桌面应用与 Web 仪表盘；提供远程代理编排、带实现转录上下文的 PR 评审（MCP 工具）、跨会话共享记忆与技能同步、多机器代理托管。支持云工作区（*.kcap.ai 或自托管）或完全本地运行（本地版）。安装方式包括桌面安装包、安装脚本原生二进制、npm 全局包；本地版依赖 systemd 与 libicu。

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

- 自动捕获编码代理会话的转录、子代理树、工具调用与 token 用量
- kcap review 提供 MCP 工具，评审时可查询实现转录
- 12 种编码代理的 hooks/扩展/MCP 自动配置（kcap setup）
- 支持云工作区与本地自托管两种运行方式

## 适用场景

- 团队实时监控多台机器上的编码代理会话
- PR 评审时查看代码变更背后的实现过程转录
- 跨代理搜索历史会话并同步团队技能与记忆

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: > Observability, orchestration, and shared memory for your AI coding-agent sessions.
> L10: **kcap** records sessions from your existing coding agents and streams them to a desktop app and web dashboard—givi
> L23: ## Supported Agents

## 星数曲线

```mermaid
xychart-beta
    title "kurrent-io/kcap 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-28", "2026-12-31"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-18 41 → 2026-12-31 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `aa08251fabc4` · [字段定义](../../DATASET.md)*
